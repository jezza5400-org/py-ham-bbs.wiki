# Getting GPS Position & Time from IC-705

This guide shows how to get GPS position and time from an Icom IC-705 into a terminal on Linux. It covers the radio setup, required permissions/packages, and the quickest ways to view GPS data (formatted or raw NMEA). Sections cover Arch and Debian/Ubuntu specifics.

## Overview
The IC-705 can output NMEA GPS data over its USB connection. The GPS sub-port commonly appears as `/dev/ttyACM1` on many systems. We'll enable GPS output on the radio, ensure your user can access the serial device, install gpsd, and view the data with simple terminal tools.

## 1) Prepare the IC-705
Before Linux can receive NMEA sentences, enable GPS output on the radio:

- MENU -> SET -> Connect -> USB Send/Keying -> GPS Out  
- Set GPS Out to: ON

While in the Connect menu, double-check the USB Serial Port settings so CI-V and GPS don’t conflict.

## 2) Confirm the device node
Plug in the radio and confirm which device node the GPS uses:

- Check kernel messages:
  - `dmesg | grep -i tty`
  - `journalctl -k | grep -i cdc_acm`
- List probable device nodes:
  - `ls /dev/ttyACM* /dev/ttyUSB*`
- Check permissions and owner:
  - `ls -l /dev/ttyACM1`

If you see multiple entries, the GPS is often the higher-numbered ACM sub-port (e.g. `/dev/ttyACM1`), but confirm on your machine.

## 3) Permissions and dependencies (Arch vs Debian/Ubuntu)

Arch Linux
- Serial ports are managed by the `uucp` group on Arch. Add your user:
  - `sudo usermod -aG uucp $USER`
  - Log out and back in (or reboot) for the change to take effect.
- Install gpsd:
  - `sudo pacman -S gpsd`

Debian / Ubuntu
- Serial ports are commonly owned by group `dialout`. Add your user:
  - `sudo usermod -aG dialout $USER`
  - Log out and back in (or reboot) for the change to take effect.
- Install gpsd and clients:
  - `sudo apt update && sudo apt install -y gpsd gpsd-clients`
  - (gpsd-clients contains `cgps` and `gpsmon`)

Note: On some systems the relevant group can be `uucp`, `dialout`, or `plugdev`. Confirm with `ls -l /dev/ttyACM1`.

## 4) Start gpsd and view GPS data

General test (foreground)
- Start gpsd in the foreground pointing to your device (example `/dev/ttyACM1`):
  - `sudo gpsd -N -n /dev/ttyACM1 -F /var/run/gpsd.sock`
  - Flags explanation: `-N` (no daemonize), `-n` (don’t wait for clients before polling)

In a new terminal, run one of these viewers:

- cgps — clean formatted display (time, latitude/longitude, altitude):
  - `cgps`

- gpsmon — more detailed diagnostic view:
  - `gpsmon`

cgps will show fix status (No Fix / 2D / 3D), timestamp, and coordinates in a compact UI.

## 5) Debian/Ubuntu: systemd/socket activation and persistent config
Debian/Ubuntu packages usually provide socket activation and an `/etc/default/gpsd` (or `/etc/default/gpsd`) config file. To enable persistent, automatic startup:

- Edit `/etc/default/gpsd` and set devices/options:
  - `sudoedit /etc/default/gpsd`
  - Example contents:
    ```
    # /etc/default/gpsd
    START_DAEMON="true"
    GPSD_OPTIONS="-n"
    DEVICES="/dev/ttyACM1"
    USBAUTO="true"
    ```
  - Save and exit.

- Enable and start the gpsd socket (recommended):
  - `sudo systemctl enable --now gpsd.socket`

- Check status:
  - `sudo systemctl status gpsd.socket`
  - `sudo systemctl status gpsd`

If you prefer manual service start:
  - `sudo systemctl enable --now gpsd.service`

Note: On some Debian/Ubuntu versions the config variables or file path may be slightly different; check `/lib/systemd/system/gpsd.socket` and `/etc/default/gpsd` for your release.

## 6) View raw NMEA (optional)
If you want the raw NMEA sentences (useful for debugging):

- Using screen:
  - `screen /dev/ttyACM1 115200`
  - (Press Ctrl-A, then K to quit screen)

- Using cat (simple, but blocking):
  - `cat /dev/ttyACM1`

- Using minicom:
  - `sudo apt install -y minicom` or `sudo pacman -S --needed minicom`
  - `minicom -D /dev/ttyACM1 -b 115200`

Note: the IC-705 USB NMEA-over-CDC often uses 115200 baud, but verify and adjust if necessary. If your user is in the correct group (dialout/uucp), you may run these without sudo.

## 7) Troubleshooting
- No device node found: check cable, USB mode on the radio, and dmesg for errors.
- cgps/gpsmon show "No Fix": wait a few minutes outdoors with a clear sky view; make sure GPS Out is enabled on the radio.
- Permission denied on /dev/ttyACM1: confirm your user is in the `uucp` (Arch) or `dialout` (Debian/Ubuntu) group and re-login.
- Data but garbled: confirm correct device node and baud rate (try raw view with screen/minicom).
- Conflicting ports: if CI-V or other services are configured to use the same USB port, adjust radio USB Serial Port settings so GPS and CI-V use separate sub-ports.

## 8) Quick checklists

Arch quick checklist
1. On IC-705: MENU → SET → Connect → USB Send/Keying → GPS Out → ON  
2. On Arch: add user to `uucp` and re-login:
   - `sudo usermod -aG uucp $USER`
3. Install gpsd:
   - `sudo pacman -S gpsd`
4. Test start:
   - `sudo gpsd -N -n /dev/ttyACM1 -F /var/run/gpsd.sock`
5. In new terminal: `cgps` or `gpsmon`

Debian/Ubuntu quick checklist
1. On IC-705: MENU → SET → Connect → USB Send/Keying → GPS Out → ON  
2. On Debian/Ubuntu: add user to `dialout` and re-login:
   - `sudo usermod -aG dialout $USER`
3. Install gpsd and clients:
   - `sudo apt update && sudo apt install -y gpsd gpsd-clients`
4. Configure `/etc/default/gpsd` with DEVICES="/dev/ttyACM1" and GPSD_OPTIONS="-n"
5. Enable socket and start:
   - `sudo systemctl enable --now gpsd.socket`
6. In new terminal: `cgps` or `gpsmon`

## Notes
- Device names may differ across distributions and kernel versions. Always confirm with `dmesg` and `ls /dev`.
- This page focuses on IC-705 + mainstream Linux distros; small changes may be necessary for other radios/OSes.
