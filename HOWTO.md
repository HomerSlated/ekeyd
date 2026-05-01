# Entropy Key Setup Guide

The Simtec Electronics Entropy Key (UDEKEY01) is a USB hardware random
number generator. This guide covers getting it working on a modern Linux
system using the `ekeyd` daemon.

## What you need

- The Entropy Key device
- The card supplied with the device, which has three items printed on it:
  - **Device Number**
  - **USB Serial** (16 characters, also visible in `dmesg`)
  - **Master Key** (treat this like a password — keep it safe)
- A Linux system with a USB port

## 1. Install build dependencies

### Void Linux
```
doas xbps-install lua51-devel lua51-luasocket
```

### Debian / Ubuntu
```
sudo apt install lua5.1 liblua5.1-dev liblua5.1-socket2
```

### Fedora / RHEL
```
sudo dnf install lua lua-devel lua-socket
```

## 2. Get the source and apply the patch

```
git clone https://github.com/BlameOmar/ekeyd.git
cd ekeyd
patch -p1 < /path/to/0001-fix-build-compatibility-with-modern-toolchains.patch
```

## 3. Build

```
cd host
make LUA_V=5.1 LUA_INC="-I/usr/include/lua5.1"
```

Adjust `LUA_INC` if your distro installs Lua headers elsewhere
(e.g. `-I/usr/include/lua` on some systems).

## 4. Install

```
sudo make install LUA_V=5.1 LUA_INC="-I/usr/include/lua5.1"
```

This installs binaries to `/usr/sbin/`, man pages, and a default
`/etc/entropykey/ekeyd.conf`.

## 5. Install service files

### runit (Void Linux)
```
sudo cp dist/etc/sv/ekeyd/run /etc/sv/ekeyd/run
sudo chmod +x /etc/sv/ekeyd/run
sudo touch /etc/sv/ekeyd/down
```

The `down` file prevents the service from starting automatically at boot
while still allowing runit to manage it. To start it on demand:

```
sudo sv start ekeyd
```

To enable auto-start at boot, remove the `down` file:

```
sudo rm /etc/sv/ekeyd/down
sudo ln -s /etc/sv/ekeyd /var/service/
```

### systemd
```
sudo cp dist/lib/systemd/system/ekeyd.service /lib/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable ekeyd
```

## 6. Install the udev rule (optional but recommended)

Creates a stable `/dev/entropykey` symlink so the device path does not
change if other CDC-ACM devices are present.

```
sudo cp dist/etc/udev/rules.d/70-entropykey.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
```

## 7. Configure

```
sudo cp /etc/entropykey/ekeyd.conf.sample /etc/entropykey/ekeyd.conf
```

Edit `/etc/entropykey/ekeyd.conf` and uncomment / set the `AddEntropyKey`
line with your device path and serial number:

```lua
AddEntropyKey("/dev/ttyACM0", "YOUR16CHARSERIAL")
```

## 8. Set the Long-Term Key

This step uses your Master Key to initialise the device. It only needs
to be done once (or whenever you reset the device).

Plug in the device, then run:

```
sudo ekey-setkey -s YOUR16CHARSERIAL -f /etc/entropykey/keyring /dev/ttyACM0
```

You will be prompted to enter the Master Key from your card. The tool
accepts it with or without spaces.

## 9. Start the daemon

### runit
```
sudo sv start ekeyd
```

Stop with `sudo sv stop ekeyd`.

### systemd
```
sudo systemctl start ekeyd
```

## 10. Verify

```
sudo ekeydctl stats 1
```

A healthy device shows:
- `KeyEnglishBadness=No failure`
- `EntropyRate` around 32000 bits/sec
- `FramingErrors=0`

The daemon feeds entropy into `/dev/random`. No application changes
are needed — the kernel mixes it in automatically.
