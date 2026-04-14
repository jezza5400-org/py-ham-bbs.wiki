# py-ham-bbs wiki

py-ham-bbs is a small, Python-based BBS-style message store-and-forward service that runs alongside a software TNC and a radio-control daemon. The wrapper coordinates transmit/receive, routes messages by AX.25 address, and uses rigctld and Direwolf to talk to the radio.

```mermaid
flowchart LR

    %% --- Students (Outside the Server) ---
    S1["Student 1"]
    S2["Student 2"]
    SN["Student N"]

    S1 <--> W
    S2 <--> W
    SN <--> W
  
    %% --- Python Wrapper ---
    subgraph HUB["Internal Wrapper (Debian Server)"]
        W["Python Script<br/>(TX/RX Pipeline)"]
        W <--"TCP"--> RIG["rigctld (CAT/CI-V)"]
        W <--"TCP"--> DW["Direwolf (software TNC)"]
    end

    %% --- Radio Hardware ---
    RIG <--"Serial: CI-V"--> RADIO["IC-705 Radio"]
    DW <--"USB (soundcard)"--> RADIO
```

How it works

- The Python wrapper runs on the server and connects to Direwolf and rigctld over TCP.
- Direwolf acts as a software TNC: it accepts and emits KISS-encoded AX.25 frames and converts those frames to/from audio for the radio.
- rigctld provides radio control (CI‑V/CAT) and is used to set frequency/mode and toggle PTT.
- The wrapper parses AX.25 address fields (source/destination) and routes acknowledgements/confirmations only to the intended callsign.

See the linked pages below for installation, protocol details, and radio-specific notes.

Pages

- [01-Installations](https://github.com/jezza5400-org/py-ham-bbs/wiki/01%E2%80%90Installations): Installation and requirements (Direwolf, rigctld, Python environment).
- [02-Framing Tips](https://github.com/jezza5400-org/py-ham-bbs/wiki/02%E2%80%90Framing-Tips): AX.25 framing, timing and reliability tips.
- [03-Bidirectional Message Protocol](https://github.com/jezza5400-org/py-ham-bbs/wiki/03%E2%80%90Bidirectional-Message-Protocol): Message format, acknowledgements and sequencing.
- [04-GPS Position and Time](https://github.com/jezza5400-org/py-ham-bbs/wiki/04%E2%80%90GPS-Position-and-Time): GPS/time-sync and position reporting considerations.
- [05-ICOM IC-705 Notes](https://github.com/jezza5400-org/py-ham-bbs/wiki/05%E2%80%90ICOM-IC%E2%80%90705-Notes): IC‑705-specific wiring, audio path and CI‑V notes.
- [06-Control Plans](https://github.com/jezza5400-org/py-ham-bbs/wiki/06%E2%80%90Control-Plans): PTT, frequency control and collision-avoidance plans.
- [07-Experimental Connected Mode](https://github.com/jezza5400-org/py-ham-bbs/wiki/07%E2%80%90Experimental-Connected-Mode): AGW connected-mode workflow, no-radio validation, and current limitations.
