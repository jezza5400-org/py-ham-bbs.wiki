# RadioLib — Overview

---

## Connection Flow

A basic end-to-end exchange between two stations:

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: Connect
    Server-->>Client: OK
    Client->>Server: Data — "Hello"
    Server-->>Client: Data — "Hello"
    Client->>Server: Close
```

---

## Software Stack

Traffic flows symmetrically through each layer on both ends:

```
Client Code
    │
    ▼
Wrapper (gRPC / Server)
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
Wrapper (gRPC)
    │
    ▼
Client Code
```

---

## Packet Timing

Packets use `type = Frame.Ctrl` and follow a simple channel-access protocol:

### Transmit
```
Packet ready
     └─► Wait for OK
               └─► Clear "On Air" flag
                         └─► Begin transmit
```

### Receive
```
Incoming signal detected
    └─► Set "On Air" flag
            └─► Enqueue request in FIFO
```

---

## Usage

### Simple — High-Level API

```python
import RadioLib

radio = RadioLib(connection="192.168.1.1:5115", src="VK3ETH")
radio.connect()

# Send a control frame
radio.send(DEST="VK3JEZ", payload="Hello world", type=Frame.Ctrl)

# Receive callback
def listen(packet: Packet):
    print(packet.SRC)
    print(packet.data)

radio.listen(listen)
```

### BBS — Raw Packet Access

```python
from RadioLib import RawRadio

radio = RawRadio()
radio.send_packet("Hello")
```