# Draft: File Search

> **Status:** Draft proposal for review. **Not adopted.** This draft proposes capability bit 21, transaction type 1030 and field ID `0x0430`. All three are pending allocation. Until the numbers are agreed, use them only between clients and servers whose users and operators have chosen to try this draft.

> **Conformance language:** The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

A client can search the connected server for files and folders by name. Each match includes the entry's name, metadata and parent path. If a search finds both `Docs/ReadMe.txt` and `Software/ReadMe.txt`, the client can use either path to request the file directly.

## Table of Contents

- [Motivation](#motivation)
- [Negotiation](#negotiation)
- [Search Files (1030)](#search-files-1030)
  - [Request](#request)
  - [Matching](#matching)
  - [Reply](#reply)
  - [One Result](#one-result)
  - [Large Files](#large-files)
  - [Reply Limits and Ordering](#reply-limits-and-ordering)
  - [Errors](#errors)
- [Server Behaviour](#server-behaviour)
- [Client Behaviour](#client-behaviour)
- [Examples](#examples)
- [Interoperability Checks](#interoperability-checks)
- [Additions to the Tables](#additions-to-the-tables)
- [Open Questions](#open-questions)

---

## Motivation

[Get File Name List (200)](Hotline.md#get-file-name-list-200) lists one folder. To find a single file, a client may have to request hundreds of folder listings and transfer thousands of unrelated entries.

The [Swift client for macOS](https://github.com/mierau/hotline/blob/7ce60aee96912ee05fd4d4ad30f9871115069f15/Hotline/State/HotlineState%2BFiles.swift#L1667-L1810) uses this brute-force approach when its cache is empty. It requests one folder listing at a time, checks each name locally and queues subfolders as it goes. Later searches can reuse cached listings, but each client has to build its own cache.

A server can search much more efficiently. It can walk the folders locally or use a filename index to avoid reading each folder on every search. Either way, the client sends one Search Files request and the server returns only the matches in one reply.

The search covers one account's view of one server. It works on the existing Hotline connection and needs no separate service. [Mnemosyne](../Mnemosyne/Client-Integration-Guide.md) serves a different use case, finding content across participating servers before connecting.

## Negotiation

| Bit | Mask | Name | Description |
|---|---|---|---|
| 21 | `0x00200000` | `CAPABILITY_FILE_SEARCH` | Search for files and folders by name with Search Files (1030) |

1. The client offers bit 21 in `DATA_CAPABILITIES` (`0x01F0`, 496) on [Login (107)](Hotline.md#login-107). The server MAY confirm it in the Login reply if it supports search and permits it for the session.
2. A server MUST NOT confirm bit 21 unless the client offered it. It MUST NOT confirm it on a [server link](Capabilities-Server-Link.md) (bit 11). No other capability is required.
3. A client MUST NOT send Search Files until both sides have set the bit and the ordinary login sequence, including [Agreed (121)](Hotline.md#agreed-121) when required, is complete. Never probe with 1030 or infer support from a version number.
4. Negotiate again on each connection. If either side omits `DATA_CAPABILITIES`, [ordinary capability negotiation](Capabilities.md#negotiation-flow) leaves File Search off. An older client receives its usual Login reply. A client on an older server can still browse with transaction 200.

Follow the [field width rules](Capabilities.md#field-width) for the whole mask. With only bit 21 set, the complete field in either direction is `01 F0 00 04 00 20 00 00`. With bits 1 and 21 set, the last four bytes are `00 20 00 02`. A receiver accepts any width and reads the low 64 bits.

---

## Search Files (1030)

**Client → Server, request/reply.** Use the ordinary [transaction header](Hotline.md#transaction-header). The request **Type** is 1030 (`0x0406`). The client chooses a nonzero **ID** for this request. The server sends one logical reply with Type 0, Is reply 1 and the same ID. There is no transfer connection.

All integers are unsigned and big-endian. At each level a [parameter list](Hotline.md#parameter-list-header) starts with a two-byte field count. Each field has a two-byte ID, a two-byte length and that many bytes of data. Receivers MUST skip unknown fields by length. A missing required field, a duplicate singleton or an invalid length makes the containing request or reply malformed.

### Request

| ID | Field | Required | Value |
|---|---|---|---|
| 201 (`0x00C9`) | File Name | Yes, once | Literal search string, 1–255 encoded bytes |
| 202 (`0x00CA`) | File Path | No, at most once | Folder to start in, measured from the account's file root |

Omitting File Path or sending a path with zero components (`00 00`) selects the account's root. A present File Path with a zero-byte payload is malformed because it lacks the component count. The request covers searchable descendants of the starting folder, excluding the folder itself. The server decides which entries are searchable under its [search policy](#server-behaviour).

Use the same [File Path (202)](Hotline.md#file-path-202) encoding in requests and results. A two-byte component count precedes the names in order from the root. Each name has two reserved bytes (send zero), one byte giving its length and that many bytes of name. A slash within a component does not separate folders.

Each path component and result name MUST occupy 1–255 bytes in the session's listing encoding and contain no NUL. An entry whose name or any parent component exceeds 255 encoded bytes is unsearchable for that session. Never truncate a name to make it fit.

### Matching

Use the encoding of [Get File Name List (200)](Hotline.md#get-file-name-list-200) for the query and all names. With [Text Encoding](Capabilities-Text-Encoding.md) active, this is UTF-8. Otherwise it is the session's listing encoding, typically Mac Roman.

The server MUST reject a query that cannot be decoded, contains NUL, is empty or consists entirely of characters with the Unicode `White_Space` property. Preserve all whitespace in any other query, including leading and trailing spaces.

Compare the query with the **name as listed to this client**, after any character substitutions. For example, if a Mac Roman listing represents a character as `?`, that position matches a literal `?`. Only entries the client can address by their listed names and paths are eligible. Parent names and file contents play no part in the match.

The comparison key for each decoded string is `NFC(DefaultCaseFold(NFC(string)))`. Use Unicode full default case folding (the C and F mappings in `CaseFolding.txt`), without locale tailoring. A match means that the query key is a contiguous substring of the name key. Return the original listing bytes. Servers may compute or index these keys however they choose.

- `STRASSE` matches `Straße.txt` because `ß` folds to `ss`.
- `İ` (U+0130) folds to `i` followed by U+0307. Thus `istanbul` does not match `İstanbul`.
- `*.txt` looks for those five literal characters.

### Reply

A successful reply has error code zero.

| ID | Field | Count | Value |
|---|---|---|---|
| 113 (`0x0071`) | Options | One | Bit 0 (`0x0001`) means the search was incomplete |
| 1072 (`0x0430`) | `DATA_FILE_SEARCH_RESULT` | Zero or more | One binary parameter list per match |

Send Options as two bytes. Receivers MUST accept two or four bytes and ignore unknown bits. Senders MUST clear unused bits.

| Bit 0 | Results | Meaning |
|---|---|---|
| Clear | None | No searchable entries matched in the requested scope |
| Clear | One or more | All matches among searchable entries were returned |
| Set | Any number, including zero | The search or reply is incomplete. Other matches may exist. |

### One Result

Each `DATA_FILE_SEARCH_RESULT` (1072) holds one standard Hotline [parameter list](Hotline.md#parameter-list-header), including its own count and **no transaction header**. Implementations can reuse the same field parser that reads a transaction body.

[List Users (348) and Update User (349)](Capabilities-Extended-Priv.md#affected-transactions) group fields by account in much the same way. Here, each list groups one directory entry with its parent and any 64-bit size. A client can tell which folder contains each of two files named `ReadMe.txt` without pairing paths and entries by their positions in the reply.

| ID | Field | Count | Value |
|---|---|---|---|
| 202 (`0x00CA`) | File Path | One | Full path of the **parent** from the account's root, including the search scope |
| 200 (`0x00C8`) | File Name with Info | One | The matching [directory entry](Hotline.md#file-name-with-info-200) |
| 497 (`0x01F1`) | `DATA_FILESIZE64` | See [Large Files](#large-files) | Unsigned 64-bit size in bytes |

The entry has a four-byte type, four-byte creator, four-byte size, four reserved zero bytes, two-byte name script, two-byte name length and the name. A folder has type `fldr`, a zero creator and a visible child count in place of the size.

[Text Encoding](Capabilities-Text-Encoding.md#affected-data) treats field 101 (`DATA_STRING`) as text. Search Files uses a dedicated binary field so a generic transcoder can pass the payload through unchanged. A component converting between session encodings MUST parse the result, convert only the embedded names and update all affected lengths. It MUST NOT transcode the container or normalise its line endings.

### Large Files

Use the session's [Large File mode](Capabilities-Large-File.md#get-file-name-list-200) (capability bit 0). This is independent of the incomplete flag in Options.

- **Mode active.** For every file, including a small file, the server MUST include exactly one `DATA_FILESIZE64` inside that file's result, immediately after File Name with Info. It gives the true unsigned 64-bit size. The size in field 200 is the lesser of the true size and `0xFFFFFFFF`. Clients use the 64-bit value. No size field at the outer level can supply a result's size.
- **Mode inactive.** The server MUST omit `DATA_FILESIZE64` and exclude files larger than `0xFFFFFFFF` bytes. As in transaction 200, exclude these files from folder counts. This omission alone does not set the incomplete flag.
- **Folders.** In either mode use the child count in field 200 and omit `DATA_FILESIZE64`.

A missing required size, a duplicate size or a size field of the wrong width makes the reply malformed.

### Reply Limits and Ordering

The two-byte field count permits 65,535 outer fields. One is required for Options, leaving **at most 65,534 results**. Each additional outer field reduces this maximum by one. The full logical body, including counts and field headers, MUST fit the four-byte Total size (`0xFFFFFFFF` bytes at most).

Each result MUST fit one field payload (65,535 bytes including its inner count and field headers). A decoder MUST check every nested length and consume exactly that payload. It MUST NOT borrow a missing field from the next result.

A suggested starting limit is 200 results or 60 KiB of body data, whichever comes first. Servers may choose other limits to suit their peers. A server MAY use ordinary transaction parts. Splitting a reply does not increase the logical limits. Reassemble the body before parsing its field list. If a limit prevents a complete reply, return only whole results and set [Options bit 0](#reply), even when no result fits.

The server chooses result order and MAY answer later requests on the same connection before a search finishes. Clients MUST correlate replies by transaction ID.

### Errors

For a negotiated Search Files request, the server MUST use the codes below in the four-byte **Error code** of the [transaction header](Hotline.md#transaction-header). Zero means success. A failure carries a nonzero code and Error (100) in the session's text encoding, with no Options or results. Clients MUST check the code first and treat unknown nonzero codes as a general failure. The message is for display only.

| Code | Meaning | When to use it |
|---|---|---|
| 1 | Search failed | General failure, including a failure that invalidates collected results |
| 2 | Invalid request | Malformed fields, invalid query or malformed path encoding |
| 3 | Folder unavailable | The starting folder is missing, hidden or inaccessible. Use the same message in all three cases. |
| 4 | Busy | Temporary capacity or rate limit. The client may retry later. |
| 5 | Search declined | Server policy disallows the search independently of the requested folder |

These meanings apply only to Search Files. If File Search was never negotiated, the server returns its usual unknown transaction error. A client MUST NOT use error text to decide whether to retry.

---

## Server Behaviour

The server chooses how to find matches, which entries it makes searchable and how it orders results. It may walk folders, query an index or use another method. Each server sets its own resource limits, including concurrency, time and result count.

**Visibility.** Every result MUST lie within the requested scope as seen by the account. Search MUST NOT reveal names, paths, child counts or other information the account cannot see when browsing. The same rule applies to errors and to results drawn from an index. A search result grants no access to the item.

**Aliases.** A server MAY follow aliases. For example, a server that exposes a shared library through an alias called `Software` can return a match under `Software/Manuals`. The parent path MUST be one the account can use in an ordinary file request. Servers that follow aliases SHOULD guard against circular references.

**Completeness.** A complete search covers the entries eligible for this account, session and server policy. Excluding an ineligible entry, such as an alias the server chooses to skip, does not make the search incomplete. If a limit interrupts the search or truncates its results, the server MUST set Options bit 0 in any successful reply.

## Client Behaviour

- Retain the original bytes of the parent components and name. Show the parent beside each match. For [Get File Info (206)](Hotline.md#get-file-info-206) or [Download File (202)](Hotline.md#download-file-202), use that parent as File Path and the entry's name as File Name. To open a folder, append its name as one component and request its listing.
- Treat each match as a listing entry. The server checks permissions again on every subsequent operation. Handle renamed or deleted entries as in the file browser.
- On an incomplete reply, tell the user and offer a narrower search. There is no continuation token. A client MAY stop waiting and discard a late reply by ID. This draft defines no cancellation transaction.
- Reject a malformed reply as a whole. Keep names as separate components and validate them before saving anything on the local filesystem.

---

## Examples

A client searches from the root for `readme` with Large Files inactive. The server finds one 123-byte text file called `ReadMe.txt` in `Docs`. The following are complete transactions, each sent in one part. Spaces separate values.

**Request**

```text
00 00 0406 0000002A 00000000 0000000C 0000000C
0001
  00C9 0006 726561646D65
```

**Reply**

```text
00 01 0000 0000002A 00000000 0000003D 0000003D
0002
  0071 0002 0000
  0430 0031
    0002
      00CA 0009 0001 0000 04 446F6373
      00C8 001E 54455854 74747874 0000007B 00000000 0000 000A 526561644D652E747874
```

The reply body is 61 bytes. The 49-byte `DATA_FILE_SEARCH_RESULT` contains the count (2 bytes), the parent field (4 + 9) and the entry field (4 + 30). The file's type and creator are `TEXT` and `ttxt`. The `0A` in `000A` is the name length. It must survive a legacy text conversion unchanged.

**The same name and path for a 4 GiB file with Large Files active**

```text
00 01 0000 0000002A 00000000 00000049 00000049
0002
  0071 0002 0000
  0430 003D
    0003
      00CA 0009 0001 0000 04 446F6373
      00C8 001E 54455854 74747874 FFFFFFFF 00000000 0000 000A 526561644D652E747874
      01F1 0008 0000000100000000
```

The true size is 4,294,967,296 bytes. With Large Files inactive and no other matches, the completed search yields the empty reply below.

**No matches**

```text
00 01 0000 0000002A 00000000 00000008 00000008
0001 0071 0002 0000
```

**Stopped before finding a match**

```text
00 01 0000 0000002A 00000000 00000008 00000008
0001 0071 0002 0001
```

**Busy**

```text
00 01 0000 0000002A 00000004 0000000A 0000000A
0001 0064 0004 42757379
```

The header carries error code 4. The four bytes in field 100 spell `Busy`.

## Interoperability Checks

Unless a check specifies otherwise, use searchable entries and allow the search to finish. Compare results without assuming an order.

| Test | Expected result |
|---|---|
| Connect an older client to a supporting server, then a supporting client to an older server | No unsolicited search bit and no Search Files request |
| Offer bit 21 and another bit the server does not support | The server can confirm bit 21 alone |
| Search `Docs` for `readme` with copies under `Docs/Notes` and `Other` | One result with parent components `Docs`, `Notes` |
| Search from the root with the same files | Two independent results with distinct parents |
| Omit File Path, then send `00 00`, then send a zero-length field | The first two select the root. The third returns Invalid request (2). |
| Search for `CAFÉ` with `cafe` followed by U+0301 in a UTF-8 listing | One match with the original decomposed name bytes |
| Send a query consisting only of U+00A0 (NO-BREAK SPACE) | Invalid request (2) |
| Search for `?` when a Mac Roman listing substitutes `?` in an addressable name | Match the visible name |
| Pass the example reply through a generic Mac Roman text converter | The entire `0x0430` payload is unchanged, including `00 0A` |
| List a 256-byte name or a file under a 256-byte parent component | Neither is searchable. This exclusion alone leaves Options bit 0 clear. |
| Search for a 4 GiB file with Large Files off, then on | Omit it without marking the reply incomplete, then return the clamped size and exact nested 64-bit size |
| Search for two files of different sizes with Large Files active | Each result has its own field 497, including for small files |
| Put a matching file in a restricted Drop Box | A search from above omits the file. Naming the Drop Box as the starting folder returns Folder unavailable (3), as for a missing folder. |
| Receive Busy (4) and Invalid request (2) with the same message text | Only Busy signals that a later retry may succeed. |
| Complete a later file listing before a search | Each reply carries the ID of its own request |
| Search a tree containing a folder alias | Either traversal policy is valid. Any matches through the alias have usable, account-visible paths. |
| Exclude aliases by policy and finish searching all eligible entries | Options bit 0 clear |
| Truncate a reply after the first of two eligible matches | One complete result and Options bit 0 set |
| Reach a time limit before finding a match and return success | No results and Options bit 0 set |
| Omit the first result's parent and supply one in the next result | Reject the reply |

---

## Additions to the Tables

All three entries are **proposed, pending allocation**. [Defined Capability Bits](Capabilities.md#defined-capability-bits) lists bit 21 as proposed for File Search. Transaction 1030 and field `0x0430` follow the [Device Proof reservations](Capabilities.md#implementation-notes) through transaction 1029 and field `0x042F` respectively. The transaction type and field ID spaces are separate.

| Bit | Mask | Name | Description | Specification |
|---|---|---|---|---|
| 21 | `0x00200000` | `CAPABILITY_FILE_SEARCH` | **Draft.** Recursive filename search on the connected server. Never on a server link. | [File Search Draft](Capabilities-File-Search.md) |

| ID | Name | Type | Description |
|---|---|---|---|
| 1030 (`0x0406`) | Search Files | Request/reply | Find files and folders by name beneath an optional starting folder |

| ID | Name | Type | Description |
|---|---|---|---|
| 1072 (`0x0430`) | `DATA_FILE_SEARCH_RESULT` | Binary, repeatable | One nested parameter list per match in a Search Files reply |

No new access bits or transfer formats are requested.

## Open Questions

Can capability bit 21, transaction type 1030 and field ID `0x0430` be set aside together? Does any client or server already use one of these numbers for another extension?
