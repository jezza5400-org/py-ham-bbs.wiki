# Welcome to the py-ham-bbs wiki!

Other repos:

- [Hamlib](https://github.com/Hamlib/Hamlib)
- [DireWolf](https://github.com/wb2osz/direwolf)

## Required software

- git
- wget
- cmake
- make
- gcc
- g++
- libasound2-dev
- libudev-dev
- libavahi-client-dev
- alsa-utils
- direwolf
- libax25
- ax25-tools
- ax25-apps
- hamlib (Arch)
- libhamlib-utils (Debian/Ubuntu)

## Install yay

AUR helper install:

```bash
sudo pacman -S --needed --noconfirm git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

## Install Hamlib

To see if your radio is supported visit: [Hamlib Supported Radios](https://github.com/Hamlib/Hamlib/wiki/Supported-Radios)

Install using package manager (Usually older version):

On Debian/Ubuntu:

```bash
sudo apt install libhamlib-utils
```

On Arch:

```bash
sudo pacman -S --needed --noconfirm hamlib
```

<details>

<summary>Or build latest version yourself</summary>

Install build deps (Debian/Ubuntu):

```bash
sudo apt install -y wget build-essential
```

Install build deps (Arch):

```bash
sudo pacman -S --needed --noconfirm wget base-devel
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

## Install DireWolf

<details>

<summary>Automatic install (Usually older version)</summary>

On Debian/Ubuntu:

```bash
sudo apt-get update
apt-cache showpkg direwolf
sudo apt-get install direwolf
```

Or on Arch:

```bash
yay -Syyu
yay -Ss direwolf
yay -S --needed --noconfirm direwolf
```

</details>

<details>

<summary>Build latest version yourself</summary>

On Debian/Ubuntu:

```bash
sudo apt install -y git gcc g++ make cmake libasound2-dev libudev-dev libavahi-client-dev pkg-config
```

Or on Arch:

```bash
sudo pacman -S --needed --noconfirm git gcc make cmake alsa-lib systemd-libs avahi pkgconf
```

Clone repo, then build and install:

```bash
cd ~
git clone --depth 1 --branch dev https://www.github.com/wb2osz/direwolf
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

## Add to usergroups:

Groups:

- dialout &rarr; serial ports on Debian/Ubuntu
- uucp &rarr; serial ports on Arch
- audio &rarr; standard audio group

```bash
sudo usermod -aG dialout,uucp,audio $USER
```

Then logout and log back in for changes to take effect.

## Install AX.25

On Debian/Ubuntu:

```bash
sudo apt install -y ax25-tools ax25-apps
```

Or on Arch:

```bash
yay -S --needed --noconfirm ax25-tools ax25-apps
```

Edit `/etc/ax25/axports` to define your radio port.

## Get configs and code

Clone this repo:

```
git clone --depth 1 https://github.com/jezza5400-org/py-ham-bbs.git
```

...

## Useful Commands

Launch direwolf without it's odd colouring:

```bash
direwolf -t 0
```

<details>

<summary>[WIP] Commands</summary>

Start direwolf with a serial console:

```bash
direwolf -t 0 -p
```

Note down the serial device that was given to you on that commands output, in my case “/dev/pts/4”

Start Kissattach:

Remember to use YOUR dev port found above, and YOUR interface name created under AX25 Configuration.

```bash
sudo kissattach -l /dev/pts/4 ax0
```

We have to run this as well for direwolf to understand the interface:

```bash
sudo kissparms -c 1 -p ax0
```

You should now be able to connect to BBS, or other packet systems now by issuing a command like this:

```bash
call ax0 kn4mkb
```

</details>