# WebSocket Message Protocol - Planed subset for use

Planed subset for use in the bidirectional message protocol. This is a simplified version of the full protocol, focusing on the core fields needed for basic message exchange and ACK handling.

```json
{
  "type": "message",
  "client_msg_id": "c1-0001",
  "source": "VK3XYZ-0",
  "destination": "VK3ABC-0",
  "ack_required": 1,
  "payload": "c00086a240404040609c8e664040406003f048656c6c6fC0"
}
```

Notes: Clients MAY include `client_msg_id` for local correlation. The server assigns authoritative `id` and `timestamp` and manages message lifecycle. The `source` value is primarily used for SSID/routing and is bound to the authenticated session by the server.

## Rationale

- Server-generated timestamp: recorded on DB write; authoritative and non-spoofable.
- Server-side computation: ordering and derived fields are calculated server-side; network latency doesn't affect stored timestamps.
- Thin clients: keep clients simple; they send data; the server validates, stores, and issues ACKs.
- De-duplication & idempotency: server persists mappings (`client_msg_id -> server_id`) and avoids duplicate processing on retries.
- Reliable ACK handling: server can return acceptance ACKs with both ids so clients can correlate and retry safely.
- Auditing & logging: authoritative `id` and `timestamp` make logs reliable and searchable for diagnostics and compliance.
- Security & routing: server enforces source binding (SSID), access controls, and correct routing.
- Scalability & flow control: central message management enables queuing, rate-limiting, and backpressure handling across workers.
- Offline/resume support: clients can reuse `client_msg_id` after reconnecting and let the server reconcile duplicate deliveries.

# WebSocket Message Protocol - General design & structure

This document defines the JSON-based WebSocket protocol.

Goals:

- Simple and human-readable
- Easy to implement in Python `asyncio` + `websockets`
- Supports both python 3.14.x and 3.13.x
- Support optional ACKs

## Overview

All application data sent over the WebSocket is a single JSON object per frame (text WebSocket frames, UTF-8 encoded).

The canonical structure for a message is intentionally small and consistent across types. Fields are designed for easy routing, deduplication, and optional ACK handling.

## Canonical message structure

Every message SHOULD follow this structure (example):

```json
{
  "type": "message",
  "client_msg_id": "c1-0001",
  "id": "019d5332-1b4c-743c-9821-25ca99a09f0a",
  "timestamp": "2026-04-03T23:32:11.123456+11:00",
  "source": "VK3XYZ-0",
  "destination": "VK3ABC-0",
  "ack_required": 0,
  "payload": "c00086a240404040609c8e664040406003f048656c6c6fC0"
}
```

Notes:

- `type`: string; one of `message`, `ack`, `control`, `error` (see Message Types).
- `client_msg_id` (string, optional): client-local correlation id; server assigns authoritative `id` and `timestamp` and persists mapping `client_msg_id -> server_id`. Clients may use it to correlate acceptance ACKs and later status updates.
- `id`: UUIDv7; unique per message (see Id guidance).
- `timestamp`: ISO 8601 timestamp including timezone.
- `source`: sender identifier; use uppercase callsign/client id (e.g. `VK3XYZ-0`).
- `destination`: receiver identifier; uppercase (e.g. `VK3ABC-0`).
- `ack_required`: integer flag controlling ACK behavior (see below).
- `payload`: application data. For `type == "message"` this is the hex byte string; for `ack`/`control`/`error` it is a JSON object.

Note: For `type == "message"` the canonical payload is raw bytes (e.g. a Python `bytes` object like `b"…"`). Because JSON cannot carry raw binary, the `payload` field MUST be serialized as a hex string when sending over the WebSocket (for example, using `bytes.hex()` in Python). On receipt, the hex string MUST be converted back into raw bytes (for example, `bytes.fromhex()` in Python) before delivering to any KISS/AX.25 decoder.

## Fields (details)

- `type` (string): one of `message`, `ack`, `control`, `error`.

- `id` (string): globally-unique identifier for this message. UUIDv7 because it is time-ordered and collision-resistant. Example form: `019d5332-1b4c-743c-9821-25ca99a09f0a`.

<img alt="uuid-v7" src="https://github.com/user-attachments/assets/e33ef139-9173-4f39-a4bf-f8bb72ad3974" />

  Generation examples:

  - Python:

    ```python
    from uuid import uuid7
    print(uuid7())
    ```

  - Node.js:

    ```js
    import { v7 as uuidv7 } from 'uuid';
    console.log(uuidv7());
    ```

  Note for Python versions < 3.14: the standard library does not include UUIDv7. Install the backport package `uuid-v7` from PyPI:

  ```bash
  pip install uuid-v7
  ```

- `timestamp` (string): ISO 8601 timestamp including timezone. Although UUIDv7 provides time-ordering, an explicit ISO 8601 timestamp is included for human readability, timezone clarity, and simpler logging/debugging.

  Generation examples:

  - Python:

    ```python
    from datetime import datetime
    from zoneinfo import ZoneInfo
    print(datetime.now(ZoneInfo("Australia/Melbourne")).isoformat())
    ```

  - Node.js:

    ```js
    import { DateTime } from "luxon";
    console.log(DateTime.now().setZone("Australia/Melbourne").toISO());
    ```

- `source` (string): sender id. Uppercase, e.g. `VK3XYZ-0`.

- `destination` (string): receiver id. Uppercase, e.g. `VK3XYZ-0`.

- `ack_required` (integer): requested ACK behavior. Enumerated values:

  - `0` - no ACK required (fire-and-forget)
  - `1` - ACK required from the primary destination (single-recipient)
  - `2` - ACK required from all recipients (e.g., group/broadcast where each recipient should ACK)

  Higher or alternate semantics may be added later; Unknown numeric values MUST be treated as 0.

- `payload` (string or object):

  - For `type == "message"`: hex byte string. Example: `c00086…c0` (FEND bytes included).
  - For all other types: a JSON object with structured fields (see Message Types examples).

  - `client_msg_id` (string, optional): client-local correlation id for matching local state to server responses. The server assigns the authoritative `id` and `timestamp` and persists the mapping `client_msg_id -> server_id`.

## Security notes (brief)

- Bind `source` to an authenticated session (TLS + token). Server `timestamp` is authoritative. Treat `client_msg_id` as advisory only.

## Message Types and examples

1) `message` - application/AX.25 payload (KISS-wrapped)

```json
{
  "type": "message",
  "client_msg_id": "c1-0001",
  "id": "019d5332-1b4c-743c-9821-25ca99a09f0a",
  "timestamp": "2026-04-03T23:32:11.123456+11:00",
  "source": "VK3XYZ-0",
  "destination": "VK3ABC-0",
  "ack_required": 1,
  "payload": "c00086a240404040609c8e664040406003f048656c6c6fC0"
}
```

Notes: the `payload` string is the raw KISS frame bytes (hex), including leading/trailing `C0` FEND bytes. The receiver should parse the hex into bytes and pass to the KISS/AX.25 handler.

2) `ack` - acknowledgment of a previous message

```json
{
  "type": "ack",
  "client_msg_id": "c1-0002",
  "id": "019d5343-1ffe-70ae-ba1e-45030756a21a",
  "timestamp": "2026-04-03T23:32:11.123456+11:00",
  "source": "VK3ABC-0",
  "destination": "VK3XYZ-0",
  "ack_required": 0,
  "payload": {
    "ack_for": "019d5332-1b4c-743c-9821-25ca99a09f0a",
    "client_msg_id": "c1-0001",
    "status": "received"
  }
}
```

Rules: `payload.ack_for` MUST contain the original message `id`. `status` values: `received`, `processed`, `failed` (extend as needed).

3) `control` - login/config/ping/etc.

```json
{
  "type": "control",
  "client_msg_id": "c1-0001",
  "id": "019d5344-7dd0-760a-990e-80cfaf7cfb28",
  "timestamp": "2026-04-03T23:32:11.123456+11:00",
  "source": "VK3XYZ-0",
  "destination": "VK3ABC-0",
  "ack_required": 0,
  "payload": {
    "subtype": "rigctl_query",
    "content": {
      "callsign": "VK3XYZ-0",
      "query": "f"
    }
  }
}
```

4) `error` - protocol or processing error

```json
{
  "type": "error",
  "client_msg_id": "c1-0001",
  "id": "019d5346-b677-7336-9a99-8a9b6439e806",
  "timestamp": "2026-04-03T23:32:11.123456+11:00",
  "source": "VK3XYZ-0",
  "destination": "VK3ABC-0",
  "ack_required": 0,
  "payload": {
    "subtype": "protocol",
    "content": {
      "message": "Invalid message format",
      "original_id": "019d5332-1b4c-…",
      "original_client_msg_id": "c1-0001"
    }
  }
}
```

## Payload encoding (KISS / AX.25)

- The KISS-wrapped AX.25 frame for `message` payloads is represented as a hex byte string (e.g., `c00086…c0`).
- Receivers should convert the hex string back into raw bytes and feed into the KISS/AX.25 decoder.

Examples:

- Python (send):

```python
payload_bytes = b"\xC0\x00\x86…\xC0"
payload_hex = payload_bytes.hex()  # serialize into JSON-safe string
# send JSON with payload set to payload_hex
```

- Python (receive):

```python
payload_hex = received_json["payload"]
payload_bytes = bytes.fromhex(payload_hex)
# now pass payload_bytes to KISS/AX.25 decoder
```

- Node.js (receive):

```js
const payloadHex = receivedJson.payload;
const payloadBytes = Buffer.from(payloadHex, 'hex');
// pass payloadBytes to KISS/AX.25 decoder
```

## Implementation notes

- All frames MUST be valid JSON objects.
- Unknown top-level fields MUST be ignored to allow forward compatibility.
- When `ack_required` is non-zero, receivers MUST send an appropriate `ack` message per the semantics above.
- Use UUIDv7 for `id`; from third party if unavailable as a standard library function.

## Error handling

- If a message is malformed, the wrapper SHOULD respond with an `error` message (see example) and MUST include the original `id` in the payload.
