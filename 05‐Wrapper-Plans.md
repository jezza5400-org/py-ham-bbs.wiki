# RadioLib — Overview (WebSocket wrapper)

## Purpose

This document describes the WebSocket-based wrapper that mediates between student clients and the radio stack. The wrapper provides a persistent, full-duplex JSON protocol for sending control frames, requesting transmit permits, and receiving packet events.

## Connection Flow

A basic exchange between a student client and the wrapper:

```mermaid
sequenceDiagram
    participant Student
    participant Wrapper

    Student->>Wrapper: WebSocket connect (ws://host:5115/)
    Wrapper-->>Student: Connected / Auth OK
    Student->>Wrapper: {"action":"tx_request","dest":"VK3JEZ","payload":"Hello"}
    Wrapper-->>Student: {"action":"tx_grant","permit":true,"id":"abc123"}
    Student->>Wrapper: {"action":"tx_frame","id":"abc123","data":"..."}
    Wrapper-->>Student: {"event":"packet","src":"VK3JEZ","data":"Hello"}
```

## Software Stack

Traffic flows symmetrically through each layer on both ends:

```
Client Code (student app)
    │
    ▼
Wrapper (WebSocket server)
    │
    ▼
AxLib
    │
    ▼
Radio  ◄──────►  EMF  ◄──────►  Radio
    │
    ▼
AxLib
    │
    ▼
Wrapper (WebSocket client/worker)
    │
    ▼
Client Code (other end or internal services)
```

## Packet Timing

WebSockets provide a persistent, full-duplex channel. The wrapper serializes access to the shared radio so multiple student clients can safely request transmit time.

Packets use `type = Frame.Ctrl` and follow this channel-access protocol:

### Transmit
```
Packet ready
     └─► Client sends "tx_request" over WebSocket
               └─► Wrapper arbitrates and replies "tx_grant"
                         └─► Client clears "On Air" flag and sends "tx_frame"
                                   └─► Wrapper transmits to radio
```

### Receive
```
Wrapper detects incoming signal
    └─► Set "On Air" flag
            └─► Wrapper enqueues packet, decodes frame
                    └─► Wrapper emits "packet" event to connected clients
```

## Message Formats

Use JSON messages with an `action` or `event` field. Examples:

Client -> Wrapper (transmit request)
```json
{
  "action": "tx_request",
  "type": "ctrl",
  "src": "VK3ETH",
  "dest": "VK3JEZ",
  "payload": "Hello world"
}
```

Wrapper -> Client (transmit grant)
```json
{
  "action": "tx_grant",
  "id": "abc123",
  "permit": true
}
```

Wrapper -> Client (received packet)
```json
{
  "event": "packet",
  "src": "VK3JEZ",
  "data": "Hello",
  "meta": { "rssi": -42, "snr": 12 }
}
```

## Usage

### Simple — High-Level API (Python, async)
Install dependency: `pip install websockets`

```python
import asyncio
import json
import websockets

async def run():
    uri = "ws://192.168.1.1:5115/"
    async with websockets.connect(uri) as ws:
        # identify
        await ws.send(json.dumps({"action":"identify","src":"VK3ETH"}))

        # request transmit
        await ws.send(json.dumps({
            "action": "tx_request",
            "type": "ctrl",
            "dest": "VK3JEZ",
            "payload": "Hello world"
        }))

        # listen for events
        async for msg in ws:
            pkt = json.loads(msg)
            if pkt.get("event") == "packet":
                print(pkt["src"]) 
                print(pkt["data"])

asyncio.run(run())
```

### BBS — Raw Packet Access
Send raw payloads using a `raw_send` action:

```python
await ws.send(json.dumps({"action":"raw_send","payload":"Hello"}))
```

## Notes

- Keep messages JSON and include `src` where applicable.
- The wrapper enforces radio access and prevents collisions by granting transmit permits.
- Use `ws://` for local/testing and `wss://` when using TLS.
