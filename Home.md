# Welcome to the py-ham-bbs wiki!

Other repos:
- [Dire Wolf](https://github.com/wb2osz/direwolf)
- [Hamlib](https://github.com/Hamlib/Hamlib)

## Required software

- git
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
- hamlib (Arch-linux)
- libhamlib-utils (Debian/Ubuntu)

## Install Hamlib

To see if your radio is supported visit: [Hamlib Supported Radios](https://github.com/Hamlib/Hamlib/wiki/Supported-Radios)

Install dependencies (debian):

```bash
sudo apt install -y libtool autoconf automake pkg-config
```

Install dependencies (Arch):

```bash
yay -S base-devel libusb
```

<details>

<summary>Automatic install (Usually older version)</summary>

On Arch-linux:

```bash
yay -S hamlib
```

On Debian/Ubuntu:

```bash
sudo apt install -y libhamlib-utils
```

</details>

<details>

<summary>Build latest version yourself</summary>

Clone the Hamlib repo and build/install:

```bash
cd ~
git clone --depth 1 https://github.com/Hamlib/Hamlib.git
cd Hamlib
mkdir build && cd build
cmake ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

</details>

## Install Dire Wolf

<details>

<summary>Automatic install (Usually older version)</summary>

On Debian / Ubuntu / Raspbian / Raspberry Pi OS:

```bash
sudo apt-get update
apt-cache showpkg direwolf
sudo apt-get install direwolf
```

Or on Red Hat / Fedora / CentOS:

```bash
sudo yum check-update
sudo yum list direwolf
sudo yum install direwolf
```

</details>

<details>

<summary>Build latest version yourself</summary>

On Debian / Ubuntu / Raspbian / Raspberry Pi OS:

```bash
sudo apt install -y git gcc g++ make cmake libasound2-dev libudev-dev libavahi-client-dev
```

Or on Red Hat / Fedora / CentOS:

```bash
sudo yum install -y git gcc gcc-c++ make alsa-lib-devel libudev-devel avahi-devel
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

</details>

## Add to usergroups:

```bash
sudo usermod -aG dialout,pulse-access,audio,plugdev $USER
```

Then logout and log back in for changes to take effect.

## Install AX.25

On Debian / Ubuntu / Raspbian / Raspberry Pi OS:

```bash
sudo apt update
sudo apt install -y libax25 ax25-tools ax25-apps
```

On Fedora:

```bash
sudo dnf install libax25 ax25-tools ax25-apps
```

<details>

<summary>On CentOS / RHEL / Rocky / AlmaLinux (difficult)</summary>

1. Install build dependencies

```bash
sudo dnf groupinstall "Development Tools"
sudo dnf install ncurses-devel git automake autoconf libtool
```

2. Build and install libax25

```bash
git clone https://github.com/ve7fet/libax25
cd libax25
./autogen.sh
./configure
make -j$(nproc)
sudo make install
sudo ldconfig
```

3. Build and install ax25-tools

```bash
git clone https://github.com/ve7fet/ax25-tools
cd ax25-tools
./autogen.sh
./configure
make -j$(nproc)
sudo make install
sudo ldconfig
```

4. Build and install ax25-apps

```bash
git clone https://github.com/ve7fet/ax25-apps
cd ax25-apps
./autogen.sh
./configure
make -j$(nproc)
sudo make install
sudo ldconfig
```

</details>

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