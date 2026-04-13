# Useful References

## AX.25/KISS References

[NotBlackMagic AX.25](https://notblackmagic.com/bitsnpieces/ax.25)

[AX.25 Demystified](https://joshuajer.red/blog/2023-01-04-APRS-and-ax25)

[DeepWiki AX.25](https://deepwiki.com/jgromes/RadioLib/3.2-ax.25-and-aprs)

[AX.25 Standard](https://www.ax25.net/AX25.2.2-Jul%2098-2.pdf)

[KISS Standard](https://www.ax25.net/kiss.aspx)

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

Escape rules:

- `0xDB` → `0xDB 0xDD`
- `0xC0` → `0xDB 0xDC`

Command byte:

- High Nibble (Bits 7-4): Port Index (0-15)
- Low Nibble (Bits 3-0): Command Code
