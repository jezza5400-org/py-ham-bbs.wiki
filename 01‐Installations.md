# Installation Guide

## Other repos

- [Astral - UV](https://docs.astral.sh/uv/)
- [Hamlib](https://github.com/Hamlib/Hamlib)
- [DireWolf](https://github.com/wb2osz/direwolf)

## Install Astral UV

On Debian/Ubuntu/Arch:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Install latest python:

```bash
uv python install 3.14
```

<details>

<summary>Useful UV commands</summary>

List installed python versions:

```bash
uv python list
```

Install/upgrade project dependencies:

```bash
uv sync --upgrade
```

Install/upgrade project dependencies (including dev dependencies):

```bash
uv sync --upgrade --all-groups
```

Run a script using uv:

```bash
uv run <script.py>
```

</details>

## Install Hamlib

To see if your radio is supported visit: [Hamlib Supported Radios](https://github.com/Hamlib/Hamlib/wiki/Supported-Radios)

Install using package manager (Usually older version):

On Debian/Ubuntu:

```bash
sudo apt install libhamlib-utils
```

On Arch:

```bash
sudo pacman -S --needed hamlib
```

<details>

<summary>Or build latest version yourself</summary>

Install build deps (Debian/Ubuntu):

```bash
sudo apt install wget build-essential
```

Install build deps (Arch):

```bash
sudo pacman -S --needed wget base-devel
```

Download the latest official Hamlib [release](https://github.com/Hamlib/Hamlib/releases):

E.g. version 4.7.0:

```bash
wget https://github.com/Hamlib/Hamlib/releases/download/4.7.0/hamlib-4.7.0.tar.gz
```

Extract and cd:

```bash
tar xf hamlib-4.7.0.tar.gz
cd hamlib-4.7.0
```

build & install:

```bash
./configure
make -j$(nproc)
sudo make install
sudo ldconfig
```

</details>

<details>

<summary>Test rigctl</summary>

Find your radio model id (take note of the first number):

```bash
rigctl -l | grep -i <radio name>
```

E.g. for the Icom IC-705

```bash
rigctl -l | grep -i IC-705
```

Returns (3085):

```bash
3085  Icom                   IC-705                  20250517.11     Stable      RIG_MODEL_IC705
```

Then connect using the model id, port (found in /dev) and relevant speed.

E.g:

```bash
rigctl --model=3085 -r /dev/ttyACM0 -s 115200
```

Then type `f` and press enter and it should show the frequency your radio is set to.

</details>

## Install DireWolf

On Debian/Ubuntu:

```bash
sudo apt update
apt-cache showpkg direwolf
sudo apt install direwolf
```

Or on Arch:

<details>

<summary>Install yay</summary>

AUR helper install:

```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

</details>

```bash
yay -Syu
yay -Ss direwolf
yay -S --needed direwolf
```

<details>

<summary>Build latest version yourself</summary>

On Debian/Ubuntu:

```bash
sudo apt install git gcc g++ make cmake libasound2-dev libudev-dev libavahi-client-dev pkg-config
```

Or on Arch:

```bash
sudo pacman -S --needed git gcc make cmake alsa-lib systemd-libs avahi pkgconf
```

Clone repo, then build and install:

```bash
cd ~
git clone --depth=1 --branch=dev https://github.com/wb2osz/direwolf.git
cd direwolf
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

<details>

<summary>HELP: direwolf complains about not finding libham</summary>

1. Make sure Hamlib installed to /usr/local/lib (default for source builds)

Check where the library actually is:

```bash
find /usr/local -name "libhamlib.so*"
```

If it’s in /usr/local/lib, continue.

2. Add /usr/local/lib to the dynamic linker path (if not already)

Create a config file:

```bash
echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/hamlib.conf
```

3. Refresh the linker cache

```bash
sudo ldconfig
```

</details>

</details>

Launch direwolf without it's odd colouring:

```bash
direwolf -t 0
```

Start direwolf with a serial console:

```bash
direwolf -p
```

Prevent direwolf complaining about APRS (we are not using it):

```bash
direwolf -q d
```

## Add to usergroups

Groups:

- dialout &rarr; serial ports on Debian/Ubuntu
- uucp &rarr; serial ports on Arch
- audio &rarr; standard audio group

```bash
sudo usermod -aG dialout,uucp,audio "$USER"
```

Then logout and log back in for changes to take effect.
