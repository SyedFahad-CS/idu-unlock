# Midway instructions: finish the JIDU6101 OpenWrt flash

This file records the state after unlocking the router and starting the image
download. The actual OpenWrt flash has **not** been done yet.

## Current status

- **Router:** JIDU6101 (Arcadyan / MediaTek `6j01`), stock firmware
  `ARCNJIO_JIDU6101_R2.0.18.2`
- **Stock address:** `https://192.168.31.1`
- **Root SSH:** enabled persistently via the `setDosPreventions` route
- **Root login:** key-based with `~/.ssh/idu_rsa` (the root password was also
  changed; it is not written in this repo)
- **Stock backup:** saved locally as `JIDU6101-RARHGLJ00089077/`; it is ignored
  by git and must **never** be committed or uploaded
- **OpenWrt version:** 25.12.6, JIDU6101 images
- **Not done yet:** the OpenWrt flash itself

### Local fix included in this fork

`idu.py` was patched to handle older JIDU6101 firmware that answers a duplicate
admin login with `code: "-1"` and `forcedLogin: true` (instead of
`ERR_LOGIN_DUPLICATE_ADMIN`) and returns the login token separated by a space.
A regression test is in `tests/test_compatibility.py`.

## Why another computer is needed

The flash is a two-stage install: it writes the OpenWrt initramfs into the spare
`ubi2` slot, reboots to `192.168.1.1`, and writes the permanent sysupgrade from
there. The temporary system and the fresh OpenWrt install do not provide usable
Wi-Fi for this, and the flasher refuses to run over a wireless interface.

The current laptop only has Wi-Fi and a phone USB tether. Use another computer
that has a wired Ethernet port, or a USB-C/USB-C to Ethernet adapter. The
router's USB port is a host port and cannot be used as a link to the laptop.

## 1. Prepare the second computer

Clone this fork:

```bash
git clone https://github.com/SyedFahad-CS/idu-unlock.git
cd idu-unlock
```

Copy these items separately over a private/local connection (USB drive or
trusted LAN), not a public share or cloud link:

1. **Root SSH private key** (`~/.ssh/idu_rsa`), placed on the second computer at
   the same path and restricted to the current user:

   ```bash
   chmod 600 ~/.ssh/idu_rsa
   ```

   On Windows, place it at `$HOME\.ssh\idu_rsa`.

2. **Only if you want to keep the verified images:** the contents of
   `firmware/downloads/6101/` from the laptop. They are git-ignored. If they are
   missing or incomplete, the flasher will download and SHA-256 verify them
   itself.

3. **The stock backup folder** `JIDU6101-RARHGLJ00089077/` (about 240 MB). It is
   not required to flash, but keep it safe as the recovery path. It contains
   Wi-Fi passwords, serial numbers, bootloader data, and raw flash partitions.

## 2. Connect by Ethernet

1. Connect an **Ethernet cable** from a LAN port of the JIDU6101 to the second
   computer's Ethernet port.
2. Disable Wi-Fi on that computer, or at least make sure traffic to
   `192.168.31.1` goes over the Ethernet interface.
3. Confirm the wired interface gets an address in `192.168.31.0/24` and the
   router answers:

   ```bash
   ip route get 192.168.31.1
   # the interface shown must be the wired one, e.g. eth0 / enp... — not wlan/wlp

   ssh -i ~/.ssh/idu_rsa -o IdentitiesOnly=yes root@192.168.31.1 'cat /tmp/deviceModel'
   # must print: JIDU6101
   ```

   On Windows use `route print` or `Get-NetRoute` to check the wired route.

## 3. Flash OpenWrt

The existing stock backup already exists, so use the lower-level flasher
directly. It will ask for confirmation before writing anything.

### Linux / macOS

```bash
chmod +x flash.sh firmware/fwflash.sh
./firmware/fwflash.sh 6101 --key ~/.ssh/idu_rsa
```

If the images are not already cached, you can verify the download first:

```bash
./firmware/fwflash.sh 6101 --download-only
```

### Windows (PowerShell)

```powershell
.\firmware\fwflash.ps1 6101 -Key $HOME\.ssh\idu_rsa
```

When prompted, type the model exactly:

```text
6101
```

Keep power and the Ethernet cable connected until the process finishes. It
writes `ubi2`, boots the initramfs, checks the MFG partition fingerprint, runs
`sysupgrade -n`, reboots again, and verifies that OpenWrt comes up with its
overlay filesystem.

Do **not** use `./flash.sh flash` on the second machine unless you want the
wrapper to create a second stock backup first (it is safe, just slower and uses
another ~240 MB).

## 4. After OpenWrt boots

OpenWrt comes up at `http://192.168.1.1`. Its fresh image starts with Wi-Fi
disabled and an empty root password, so keep the Ethernet cable connected for
initial setup.

```bash
ssh root@192.168.1.1
passwd
```

Set a root password, then configure Wi-Fi and the rest of the network in LuCI
or with UCI. Once Wi-Fi is configured, the router can be used without Ethernet.

## Recovery notes

- The stock backup is in `JIDU6101-RARHGLJ00089077/` (local only, git-ignored).
- Flashing over Wi-Fi is deliberately refused; do not bypass that check.
- No UART pin photo is published for JIDU6101, so treat a failed flash as a
  potentially hard-to-recover state. Do not pull power during `ubiformat` or
  `sysupgrade`.
- See `README.md`, `OPENWRT.md`, and `docs/models/JIDU6101.md` for the full
  reference and recovery commands.
