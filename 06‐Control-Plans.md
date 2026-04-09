# Remote Radio Control + Direwolf (No Serial Contention) using rigctld + NET rigctl

This page documents the recommended way to run **Direwolf** (full TX/RX, including FX.25 if enabled) while also keeping **remote control of the radio** (IC-705) available via **Hamlib** commands — *without Direwolf locking `/dev/ttyACM0`*.

The key idea is:

- **Exactly one process** should open the physical radio serial device (`/dev/ttyACM0`).
- That process is **`rigctld`** (Hamlib’s TCP radio control daemon).
- Everything else talks to `rigctld` over TCP using Hamlib **model 2: `NET rigctl`**.

This avoids the classic problem where:

- Direwolf uses `PTT RIG 3085 /dev/ttyACM0` and blocks other tools from using CAT, OR
- multiple apps fight over `/dev/ttyACM0` and you get random failures.

---

## Why this works

### Hamlib components

- **`rigctld`**: owns the physical radio connection (IC-705 via `/dev/ttyACM0`) and exposes a TCP server (default port `4532`).
- **Hamlib model `2` (“NET rigctl”)**: a client backend that speaks the rigctld TCP protocol.

### Data path vs Control path

- **Control path** (CAT/PTT): `rigctl` / scripts / apps → `rigctld` → IC-705
- **Packet data path** (audio + frames): Python app → Direwolf KISS TCP → Direwolf modem → IC-705 audio (USB) → RF

Direwolf still keys PTT (so it keeps correct TX timing), but it does so **through rigctld** instead of opening the serial port directly.

---

## Requirements / assumptions

- IC-705 is connected via USB (CAT shows as `/dev/ttyACM0` on Linux).
- You have Hamlib installed with:
  - model `3085` = IC-705
  - model `2` = NET rigctl  
  Verify with:

  ```bash
  rigctl -l | rg -i "NET rigctl|IC-705"
  ```

- Direwolf is built with optional hamlib support (Direwolf banner should include `hamlib`).

---

## Architecture overview (diagram)

```text
          ┌────────────────────────────────┐
          │          Your scripts          │
          │  rigctl / Python / dashboards  │
          └───────────────┬────────────────┘
                          │ TCP (rigctld protocol)
                          │  model 2: NET rigctl
                          v
          ┌────────────────────────────────┐
          │            rigctld             │
          │  (ONLY process using ttyACM0)  │
          └───────────────┬────────────────┘
                          │ USB CAT / CI-V
                          v
                     ┌────────┐
                     │ IC-705 │
                     └────────┘
                          ^
                          │ Audio in/out over USB (FM-D)
                          │
          ┌───────────────┴───────────────┐
          │            Direwolf           │
          │  KISS TCP + modem + FX.25 TX  │
          └───────────────┬───────────────┘
                          │ TCP (KISS)
                          v
          ┌─────────────────────────────────┐
          │   py-ham-bbs Python program     │
          │  AX.25 + KISS framing (client)  │
          └─────────────────────────────────┘
```

---

## Step 1: Start rigctld (IC-705 owner)

### Local-only (recommended default)

This binds rigctld to the local machine only (more secure):

```bash
rigctld -m 3085 -r /dev/ttyACM0 -T 127.0.0.1 -t 4532
```

Optional: add verbosity while debugging:

```bash
rigctld -m 3085 -r /dev/ttyACM0 -T 127.0.0.1 -t 4532 -vvvv
```

### LAN-accessible (not recommended unless protected)

**WARNING:** rigctld has no real authentication; do not expose it to the public internet.

```bash
rigctld -m 3085 -r /dev/ttyACM0 -T 0.0.0.0 -t 4532
```

Better: bind to a specific LAN IP instead of 0.0.0.0.

---

## Step 2: Verify control works via NET rigctl

### Interactive rigctl (connect to rigctld)

```bash
rigctl -m 2 -r 127.0.0.1:4532
```

Inside the prompt:

- `f` = get frequency
- `F <Hz>` = set frequency
- `m` / `M <MODE> <PASSBAND>` = get/set mode
- `t` / `T <0|1|2|3>` = get/set PTT  
  (0=RX, 1=TX, 3=TX data)

### One-shot examples (no interactive shell)

Get frequency:

```bash
rigctl -m 2 -r 127.0.0.1:4532 f
```

Set frequency to 439.100 MHz:

```bash
rigctl -m 2 -r 127.0.0.1:4532 F 439100000
```

Set mode to FM (passband 0 = backend default):

```bash
rigctl -m 2 -r 127.0.0.1:4532 M FM 0
```

Key/unkey PTT:

```bash
rigctl -m 2 -r 127.0.0.1:4532 T 1
rigctl -m 2 -r 127.0.0.1:4532 T 0
```

---

## Step 3: Configure Direwolf to use rigctld for PTT

In `direwolf.conf`, do **NOT** use the physical rig model and device path:

**Bad (blocks /dev/ttyACM0):**

```conf
PTT RIG 3085 /dev/ttyACM0
```

**Good (PTT through rigctld over TCP):**

```conf
PTT RIG 2 127.0.0.1:4532
```

Full example (minimal):

```conf
ADEVICE pipewire
ACHANNELS 1
MODEM 1200

PTT RIG 2 127.0.0.1:4532

KISSPORT 8001
AGWPORT 0

FX25TX 1
```

Now Direwolf will:

- key PTT via rigctld
- keep its normal TX timing and RX decoding behavior
- still provide the KISS TCP port (`8001`) for your Python code and for students to connect and listen

---

## Step 4: Run Direwolf, then run the Python KISS client

Start Direwolf:

```bash
direwolf
```

Then start your KISS client app (example from this repo):

```bash
python src/direwolf_text.py
```

Students can also connect to the KISS port directly (read-only clients) to see decoded frames.

---

## Operational notes / best practices

### 1) Avoid “two masters” changing radio state

You have *serial contention* solved, but two TCP clients can still change frequency/mode while Direwolf is transmitting.

Recommended:

- keep the radio in FM-D/data mode for packet
- avoid retuning while the station is actively transmitting packet
- consider a single “radio management” script/service that applies safe policies (later improvement)

### 2) Security

- Binding rigctld to `127.0.0.1` is safest.
- For remote access, use:
  - VPN, or
  - SSH tunneling:

    ```bash
    ssh -L 4532:127.0.0.1:4532 user@school-site-host
    ```

  Then on your local computer:

  ```bash
  rigctl -m 2 -r 127.0.0.1:4532
  ```

### 3) Ports

- rigctld default port is `4532` (even ports recommended).
- Direwolf KISS TCP in this repo defaults to `8001`.

---

## Troubleshooting

### Direwolf cannot key PTT

- Ensure rigctld is running first and listening:

  ```bash
  ss -lntp | rg 4532
  ```

- Ensure rigctl can toggle PTT via NET rigctl:

  ```bash
  rigctl -m 2 -r 127.0.0.1:4532 T 1
  rigctl -m 2 -r 127.0.0.1:4532 T 0
  ```

- If rigctl can’t key PTT, the issue is rigctld↔radio (not Direwolf).

### Radio state out of sync (common with Icom CI-V)

Icom rigs can get out of sync if the operator changes VFO/mode on the radio itself.
Best practice: always set VFO/mode explicitly from the controlling software, and avoid manual knob changes while automation is running.
