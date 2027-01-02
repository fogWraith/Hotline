# Hotline Tracker Federation (HTFD)

> Last updated: January 2, 2027

**Companion specification to [Tracker Protocol v3](Tracker-Protocol-v3.md)**

---

## Overview

Federation allows trackers to exchange server lists, so a client connected to one tracker can discover servers registered on another. This enables a decentralized network of trackers without requiring servers to register with every tracker individually.

This is an **optional** companion protocol to the v3 tracker protocol. A tracker implementing v3 does not need to support federation.

Federation connections use **TCP on port 5498**, the same port as client listing. The tracker distinguishes federation connections from listing and HTCI connections by the 4-byte magic. They can be encrypted, which is described in [Federation over TLS](#federation-over-tls).

---

## TLV Field Range

HTFD uses TLV field IDs in the range **0x0700–0x07FF**, reserved by the core v3 specification.

---

## Federation Handshake

**Initiating tracker sends** (8 bytes):

| Offset | Size | Field         | Type  | Value      | Description                    |
|--------|------|---------------|-------|------------|--------------------------------|
| 0      | 4    | Magic         | bytes | `"HTFD"`   | `0x48544644` (Hotline Federation) |
| 4      | 2    | Version       | u16   | `0x0001`   | Federation protocol version 1  |
| 6      | 2    | Feature flags | u16   | bitmask    | Federation features supported  |

**Responding tracker sends** (8 bytes): Same format, echoing magic and version with its own feature flags.

**Feature flags:**

| Bit | Name        | Meaning                                                    |
|-----|-------------|------------------------------------------------------------|
| 0   | `DELTA`     | Supports delta updates                                     |
| 1   | `SIGNATURE` | Signs its exchange requests with Ed25519 (`FED_SIGNATURE`) |

Other bits are reserved and MUST be sent as 0.

---

## Server List Exchange

After the federation handshake, the trackers exchange their server lists:

**Exchange request:**

| Offset | Size | Field        | Type  | Description                                  |
|--------|------|--------------|-------|----------------------------------------------|
| 0      | 2    | Message type | u16   | `0x0100` = full list exchange                |
| 2      | 2    | Field count  | u16   | TLV auth/metadata fields                     |
| 4      | var  | TLV fields   | TLV[] | Tracker identity, auth credentials           |

**Exchange response:** Standard listing response format (same as client listing), containing all non-promoted, non-private servers.

### Metadata Propagation

Federated server records carry the same TLV metadata block as a v3 listing response. Field-range behavior:

| Range         | Category                  | Federation behavior                                  |
|---------------|---------------------------|------------------------------------------------------|
| 0x0100–0x01FF | Address and network       | Pass through verbatim                                |
| 0x0200–0x02FF | Descriptive metadata      | Pass through verbatim                                |
| 0x0300–0x03FF | Capabilities and flags    | Pass through verbatim                                |
| 0x0400–0x04FF | Content index             | Pass through verbatim                                |
| 0x0500–0x05FF | Privacy and visibility    | Pass through verbatim, subject to propagation rules below |
| 0x0600–0x06FF | Tracker-injected          | **MUST NOT** be federated; the receiving tracker injects its own |
| 0x0700–0x07FF | Federation-internal       | Used between peers; not exposed to listing clients   |

Unknown field IDs MUST be passed through unchanged. This preserves forward compatibility when new TLVs are introduced to the v3 core spec.

Notes on specific fields:

- **`MIN_PROTOCOL_VERSION` (0x0210)** is a server-level floor for *client login* and has no meaning at the tracker-to-tracker layer. Federation peers MUST NOT apply this field as a filter or refuse exchange based on it.
- **`PEAK_24H` / `AVG_24H` (0x0211 / 0x0212)** are point-in-time samples taken on the originating server. Trackers SHOULD prefer `DELTA_UPDATE` over a long full-list refresh interval to keep these values fresh; clients SHOULD treat them as approximate when they arrive via federation.
- **`LAST_CHAT_TIMESTAMP` (0x0455)** carries the privacy contract from the originating server: only public-room broadcasts may advance it. Federation layers MUST NOT synthesize, backfill, or otherwise advance this clock; the value is opaque pass-through metadata.
- **`HOPE_CIPHERS` (0x0309)** is auto-derived from the originating server's compiled cipher registry. Pass through verbatim.

Trackers MAY maintain persistent federation connections and use delta update messages (`DELTA_ADD`, `DELTA_REMOVE`, `DELTA_UPDATE`) for incremental changes:

| Type     | Name             | Payload                                    |
|----------|------------------|--------------------------------------------|
| `0x0010` | `DELTA_ADD`      | Full server record (new server appeared)   |
| `0x0011` | `DELTA_REMOVE`   | Address type + address + port              |
| `0x0012` | `DELTA_UPDATE`   | Full server record (metadata changed)      |

---

## Trust and Identity

Each tracker has a unique identity for federation:

| Field ID | Name              | Type   | Description                              |
|----------|-------------------|--------|------------------------------------------|
| 0x0700   | `TRACKER_ID`      | bytes  | 32-byte unique tracker identifier        |
| 0x0701   | `TRACKER_NAME`    | string | Display name of the tracker              |
| 0x0702   | `TRACKER_DESC`    | string | Tracker description                      |
| 0x0703   | `TRACKER_CONTACT` | string | Operator contact (email/URL)             |
| 0x0704   | `TRACKER_POLICY`  | string | URL to tracker policy/terms              |
| 0x0710   | `FED_SIGNATURE`   | bytes  | 64-byte Ed25519 signature over the exchange request |
| 0x0720   | `FED_HOP_COUNT`   | u8     | In a server record: how many federation hops it has taken. 1 when the sender is the tracker it registered with |
| 0x0730   | `FED_SHARED_SECRET` | string | In an exchange request: the secret the two trackers agreed on |

`TRACKER_ID` is used in two places. In an exchange request it identifies the sender. In a server record it names the tracker the server registered with (see propagation rule 4).

### Authenticating a Peer

The tracker that receives an exchange request MUST check who sent it before it sends its list. It accepts a peer that its operator has configured, by one or both of:

- **Shared secret:** the request carries the `FED_SHARED_SECRET` configured for that peer. Compare it in constant time.
- **Signature:** the request carries the `TRACKER_ID` configured for that peer, and a `FED_SIGNATURE` that is valid for it. The `TRACKER_ID` is the peer's Ed25519 public key. Over TLS, the peer's certificate takes the place of the signature.

When both are configured for a peer, both MUST match.

A valid signature proves only that the sender holds the key it names, and anyone can make a key. A `TRACKER_ID` that isn't configured MUST be refused, however well it is signed. The source address is not proof of identity either, and MUST NOT be accepted in place of a secret or signature.

`FED_SIGNATURE` covers all other TLV fields of the request, encoded as they are sent and in the same order. The message type and field count are not covered. The signature field itself is left out of the signed data, wherever it stands.

To refuse a peer, close the connection without a response. Trackers SHOULD log the `TRACKER_ID` of a refused peer, so that an operator can add it after confirming it with the other side.

**Security note:** without TLS, neither credential protects against someone who can read the connection. The secret travels as it is, and a signed request can be repeated. The initiating tracker also can't tell who answers it, so someone who can redirect the connection receives the secret and can send back any list they like. Trackers SHOULD therefore federate over TLS.

### Federation over TLS

Over TLS, each tracker proves who it is with the identity key it already has. Certificate authorities and host names play no part, and there are no certificates to obtain or renew.

A tracker's **identity certificate** is a self-signed X.509 certificate whose public key is the tracker's `TRACKER_ID` (Ed25519). The tracker can make a new one whenever it needs it.

**Configuration:** the two operators agree to use TLS. Each configures the other's `TRACKER_ID`, and that TLS is required for that peer.

**Connecting:**

1. The initiating tracker opens a TCP connection to the usual port and starts a TLS handshake. It offers the ALPN protocol `htfd` (`0x68 0x74 0x66 0x64`) and no other.
2. The responding tracker recognizes TLS by the first byte (`0x16`, where a connection without TLS starts with the first letter of a magic) and federation by the ALPN protocol. It selects `htfd`, presents its identity certificate and requests one from the initiating tracker.
3. The initiating tracker checks that `htfd` was selected, and that the public key in the certificate is the `TRACKER_ID` configured for this peer. If either is wrong, it closes the connection without sending its own certificate or a request.
4. The initiating tracker presents its own identity certificate. The responding tracker checks that the public key in it is the `TRACKER_ID` of a configured peer, and closes the connection if it isn't.
5. The [federation handshake](#federation-handshake) and the exchange follow inside the TLS connection.

Both sides MUST use TLS 1.3, without session resumption or early data (0-RTT). Only the public key in a certificate counts. Its names, dates and issuer MUST be ignored, as the TLS handshake itself proves that the sender holds the key.

A connection that doesn't offer `htfd` is a listing connection, and gets the certificate that the tracker uses for its clients. A tracker can federate over TLS without offering TLS to clients.

**The exchange request** is the same as without TLS, with these differences:

- A `TRACKER_ID` in the request MUST be the one in the sender's certificate. If it isn't, the request is refused.
- `FED_SIGNATURE` SHOULD be left out, and isn't checked. It doesn't say who it is meant for, so the receiver could pass it on to another tracker that accepts the sender without TLS.
- If a shared secret is configured for the peer as well, it still has to match.

**No fallback:** for a peer that is configured to use TLS,

- the initiating tracker MUST NOT connect without TLS, whatever made the TLS connection fail. Otherwise anyone who can disturb the connection could make it send the secret in the clear.
- the responding tracker MUST refuse an exchange request that arrives without TLS, even one with a valid secret or signature. It could be a recorded one.

The advice in the core specification that clients retry without TLS doesn't apply here.

**Proxies:** a proxy that decrypts TLS in front of the tracker can't present the identity certificate. It has to pass federation connections through unopened.

---

## Propagation Rules

| Rule | Description                                                          |
|------|----------------------------------------------------------------------|
| 1    | **Promoted entries are never federated.** `IS_PROMOTED` records are local to the originating tracker. |
| 2    | **Private listings are never federated.** `PRIVATE_LISTING` servers are excluded from exchange. |
| 2a   | **Category-based policy.** Trackers MAY refuse to federate (outbound) or drop on receipt (inbound) records carrying specific `LISTING_CATEGORY` (0x0501) values per local policy. One configuration is to drop `4` (warez) at the federation boundary so each tracker operator retains control over their tracker's content profile. The decision is unilateral and requires no signaling to the peer. |
| 3    | **Hop limit.** Federated records include a hop counter (max 2). A record received via federation is not re-federated beyond the configured limit to prevent infinite loops. |
| 4    | **Origin tracking.** Each federated record carries the originating `TRACKER_ID`. The receiving tracker stores this and can attribute servers to their source. |
| 5    | **Expiry.** Federated records expire using the same rules as locally registered records. If the upstream tracker stops sending updates, the records are removed. |

---

## Rate Limiting

| Target                   | Recommended Limit       |
|--------------------------|-------------------------|
| Federation connections   | 1 per minute per peer   |
