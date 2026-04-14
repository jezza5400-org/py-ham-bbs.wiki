# Useful References

## AX.25/KISS References

[NotBlackMagic AX.25](https://notblackmagic.com/bitsnpieces/ax.25)

[AX.25 Demystified](https://joshuajer.red/blog/2023-01-04-APRS-and-ax25)

[DeepWiki AX.25](https://deepwiki.com/jgromes/RadioLib/3.2-ax.25-and-aprs)

[AX.25 Standard](https://www.ax25.net/AX25.2.2-Jul%2098-2.pdf)

[KISS Standard](https://www.ax25.net/kiss.aspx)

[AGWPE API Notes](https://www.on7lds.net/42/sites/default/files/AGWPEAPI.HTM)

## Make AX.25 frame

Direwolf expects:

- Destination (7 bytes)
- Source (7 bytes)
- Digipeaters (optional, 7 bytes each)
- Control (usually `0x03`)
- PID (usually `0xF0`)
- Info (payload)

## Wrap the AX.25 frame in a KISS frame

KISS format:

`0xC0  <Command byte>  <AX25_FRAME>  0xC0`

KISS frame layout reference:

![KISS AX.25 Frame](https://notblackmagic.com/bitsnpieces/ax.25/img/KISS_AX25_Frame.png)

Escape rules:

- `0xDB` → `0xDB 0xDD`
- `0xC0` → `0xDB 0xDC`

Command byte:

- High Nibble (Bits 7-4): Port Index (0-15)
- Low Nibble (Bits 3-0): Command Code

Practical notes:

- For normal data frames, command code is usually `0x0`.
- Example for port 2 data frame: command byte `0x20` (`0010 0000`).
- Back-to-back `0xC0` delimiters are frame separators; they are not payload bytes.

## AGW framing (typical format)

AGW does not use KISS-style `0xC0` delimiters. It uses a fixed-size
header followed by an optional data area.

Typical AGW frame on TCP stream:

`<36-byte AGW header><DataLen bytes of data>`

### AGW 36-byte header layout

| Offset | Size | Field | Notes |
| ------ | ---- | ----- | ----- |
| 0 | 1 | Port | `0=Port1`, `1=Port2`, etc. |
| 1 | 3 | Reserved | Set to `0x00` when sending |
| 4 | 1 | DataKind | Message type, e.g. `C`, `D`, `d`, `X`, `x`, `M` |
| 5 | 1 | Reserved | Set to `0x00` |
| 6 | 1 | PID | Usually `0x00` when unused, `0xF0` for AX.25 text/info payloads |
| 7 | 1 | Reserved | Set to `0x00` |
| 8 | 10 | CallFrom | ASCII callsign-SSID, null-terminated/padded |
| 18 | 10 | CallTo | ASCII callsign-SSID, null-terminated/padded |
| 28 | 4 | DataLen | 32-bit little-endian payload length |
| 32 | 4 | User | Reserved, usually `0x00000000` |

### Common AGW examples

- `X` register callsign: `DataLen=0`, `CallFrom=<local call>`
- `C` connect request: `DataLen=0`, `CallFrom=<local>`, `CallTo=<remote>`
- `D` connected data: `DataLen>0`, bytes after header are connected-mode payload data
- `d` disconnect: usually `DataLen=0`, with `CallFrom` and `CallTo` set for the session

### Parsing tip

Because AGW rides on TCP, reads can split or combine packets. Always:

1. Read exactly 36 bytes for the header.
2. Decode `DataLen` (little-endian).
3. Read exactly `DataLen` bytes for payload.
