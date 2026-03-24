Useful References
=================

AX.25/KISS References
-----

[NotBlackMagic AX.25](https://notblackmagic.com/bitsnpieces/ax.25)

[AX.25 Demystified](https://joshuajer.red/blog/2023-01-04-APRS-and-ax25)

[DeepWiki AX.25](https://deepwiki.com/jgromes/RadioLib/3.2-ax.25-and-aprs)

[KISS Standard](https://www.ax25.net/kiss.aspx)

Kiss
----

**1. Make AX.25 frame**

Direwolf expects:

- Destination (7 bytes)
- Source (7 bytes)
- Digipeaters (optional, 7 bytes each)
- Control (usually `0x03`)
- PID (usually `0xF0`)
- Info (payload)
- **FCS optional** (Direwolf can compute it)

**2. Wrap the AX.25 frame in a KISS frame**

KISS format:

`0xC0  0x00  <AX25_FRAME>  0xC0`

Escape rules:

- `0xDB` → `0xDB 0xDD`
- `0xC0` → `0xDB 0xDC`