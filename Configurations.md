# Configurations

## Get configs and code

Clone this repo:

```bash
git clone --depth=1 https://github.com/jezza5400-org/py-ham-bbs.git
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