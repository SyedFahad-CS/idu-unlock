# Flash OpenWrt from a Windows laptop over Ethernet

These are the steps to finish the JIDU6101 OpenWrt install from a **Windows**
computer that has a wired Ethernet port. The router is already unlocked and
backed up, and the OpenWrt images are already downloaded and verified on the
original laptop.

> **Important:** The Windows flasher does **not** check whether you are on
> Wi-Fi. You must disconnect/disable Wi-Fi and verify the route to
> `192.168.31.1` goes over the Ethernet adapter before flashing.

## Current router state

- Model: **JIDU6101** (Arcadyan / MediaTek `6j01`)
- Stock firmware: `ARCNJIO_JIDU6101_R2.0.18.2`
- Stock address: `192.168.31.1`
- Root SSH: enabled and persistent; log in as `root` with the key `idu_rsa`
- Stock backup: `JIDU6101-RARHGLJ00089077\` (local only, **never upload it**)
- OpenWrt target: 25.12.6, JIDU6101 images
- The flash has **not** been run yet

## 1. Prepare the Windows laptop

You need:

- Windows 10/11 with an Ethernet port (or USB-C/USB Ethernet adapter)
- Ethernet cable
- OpenSSH Client (`ssh` and `scp` available in PowerShell)
- PowerShell
- The files below copied from the original laptop over a USB drive or another
  private/local transfer

Check OpenSSH in PowerShell:

```powershell
ssh -V
Get-Command ssh, scp
```

If `ssh` is not recognized, open PowerShell as Administrator and run:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

## 2. Get the repository on Windows

Option A — clone the fork (requires internet):

```powershell
cd $HOME
git clone https://github.com/SyedFahad-CS/idu-unlock.git
cd idu-unlock
```

Option B — copy the whole `idu-unlock` folder from the original laptop to a
folder such as `C:\Users\<you>\idu-unlock`.

If PowerShell blocks the script, allow it for this window only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## 3. Copy the SSH key and backup

Copy the private key `idu_rsa` from the original laptop into:

```text
%USERPROFILE%\.ssh\idu_rsa
```

Then restrict its permissions so OpenSSH accepts it:

```powershell
mkdir "$HOME\.ssh" -Force
icacls "$HOME\.ssh\idu_rsa" /inheritance:r
icacls "$HOME\.ssh\idu_rsa" /grant:r "$($env:USERNAME):(R)"
```

Copy the stock backup folder `JIDU6101-RARHGLJ00089077\` to a safe local path
on Windows or keep it on the USB drive. It is not needed to flash, but it is
the recovery copy. It contains Wi-Fi passwords, serial numbers, bootloader
data, and raw partitions — keep it private and do not commit/upload it.

The key and backup are **not** in the git repo. Do not add them to it.

## 4. Get the OpenWrt images

The images are git-ignored, so a fresh clone will not have them.

**If copying from the original laptop:** copy all files from the original:

```text
firmware\downloads\6101\
```

to the same relative folder on Windows:

```text
idu-unlock\firmware\downloads\6101\
```

The three files are:

```text
openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6101-initramfs-factory.ubi
openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6101-squashfs-sysupgrade.bin
openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6101-initramfs-kernel.bin
```

**If not copying them:** while Wi-Fi/internet is still available on Windows,
download and verify them first:

```powershell
cd $HOME\idu-unlock
.\firmware\fwflash.ps1 6101 -DownloadOnly
```

Do this **before** switching to the router's Ethernet link, because the router LAN
has no internet during setup.

The flasher verifies every file against the SHA-256 in
`firmware\manifest.json` before flashing.

## 5. Connect Ethernet and disable Wi-Fi

1. Connect the Ethernet cable from a **LAN port of the JIDU6101** to the
   Windows laptop's Ethernet port.
2. Disconnect/disable Wi-Fi on the Windows laptop. This is important because the
   router and some hotspots both use `192.168.31.0/24`.

   You can disconnect Wi-Fi from the taskbar, or disable the adapter in an
   Administrator PowerShell:

   ```powershell
   Get-NetAdapter
   Disable-NetAdapter -Name "Wi-Fi" -Confirm:$false
   ```

3. Confirm the Ethernet adapter has a `192.168.31.x` address:

   ```powershell
   Get-NetIPConfiguration
   ipconfig
   ```

   If it does not get a DHCP address, set a static IPv4 address temporarily, for
   example:

   ```text
   IP address:      192.168.31.2
   Subnet mask:     255.255.255.0
   Default gateway: 192.168.31.1
   ```

4. Confirm the router answers on SSH:

   ```powershell
   Test-NetConnection 192.168.31.1 -Port 22
   ```

   That should show `TcpTestSucceeded : True`.

5. Confirm key login and the model:

   ```powershell
   ssh -i $HOME\.ssh\idu_rsa -o IdentitiesOnly=yes root@192.168.31.1 "cat /tmp/deviceModel"
   ```

   It must print:

   ```text
   JIDU6101
   ```

   If SSH asks for a host-key confirmation, type `yes`. If it rejects the key
   permissions, re-run the `icacls` commands above.

## 6. Flash OpenWrt

From the repo root on Windows:

```powershell
cd $HOME\idu-unlock
.\firmware\fwflash.ps1 6101 -Key $HOME\.ssh\idu_rsa
```

Optional dry run first (prints the steps without writing anything):

```powershell
.\firmware\fwflash.ps1 6101 -Key $HOME\.ssh\idu_rsa -DryRun
```

When prompted, type the model and press Enter:

```text
6101
```

Do **not** use `-Yes` unless you are sure everything is connected correctly.
Keep the laptop plugged in, the Ethernet cable connected, and the router powered
on until the whole process finishes.

The flasher will:

1. Check root SSH with the key and verify the connected model is `JIDU6101`.
2. Fingerprint the stock router's MFG partition.
3. Upload the factory initramfs UBI and the on-router script.
4. Write the spare `ubi2` slot; the router reboots itself.
5. Wait for OpenWrt initramfs at `192.168.1.1`, verify the MFG fingerprint
   matches the stock router.
6. Upload the permanent sysupgrade image and run `sysupgrade -n`.
7. Wait for permanent OpenWrt at `192.168.1.1` and verify the overlay filesystem.

The address changes from `192.168.31.1` to **`192.168.1.1`** during the flash.
The Windows Ethernet adapter should get a new `192.168.1.x` address when the
router boots into OpenWrt. If you set a static IP earlier, switch back to DHCP
or set a `192.168.1.x` address after the first reboot.

### If it fails

- **No SSH on `192.168.1.1`:** wait a little longer, make sure the cable is in a
  router **LAN** port (not WAN), and confirm the adapter has a `192.168.1.x`
  address. Do not unplug power during `ubiformat` or `sysupgrade`.
- **Image hash mismatch:** delete the affected file from
  `firmware\downloads\6101\` and rerun `-DownloadOnly` while internet is
  available.
- **Execution policy error:** run `Set-ExecutionPolicy -Scope Process
  -ExecutionPolicy Bypass` in the same PowerShell window.
- **Router not found at `192.168.31.1`:** disable Wi-Fi, check the cable/adapter,
  and verify `Get-NetIPConfiguration` shows an address in `192.168.31.0/24`.
- **Unexpected failure:** stop and do not power-cycle during a write. The stock
  backup in `JIDU6101-RARHGLJ00089077\` is the recovery copy. See `README.md`,
  `OPENWRT.md`, and `docs/models/JIDU6101.md`.

## 7. After OpenWrt boots

OpenWrt comes up at `http://192.168.1.1`. A fresh OpenWrt image has Wi-Fi
disabled and an empty root password, so keep the Ethernet cable connected for
initial setup.

In PowerShell:

```powershell
ssh root@192.168.1.1
```

Press Enter when prompted for a password, then set a new root password:

```sh
passwd
```

Then configure Wi-Fi, SSID, country, and the rest of the network in LuCI at
`http://192.168.1.1` or via UCI/SSH. Once Wi-Fi is configured, the router can
be used without Ethernet.
