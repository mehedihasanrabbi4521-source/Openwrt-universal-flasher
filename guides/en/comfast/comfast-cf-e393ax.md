# COMFAST CF-E393AX — OpenWrt Install Guide

[বাংলা](../../bn/comfast/comfast-cf-e393ax.md) · [All routers](../../README.md) · [COMFAST](../../brands/comfast.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ✅ LAN cable |
| Hardware revision | not recorded, check the label |
| RAM / Flash | 256 MB / 128 MB |
| OpenWrt target | `mediatek/filogic` |
| OpenWrt profile | `comfast_cf-e393ax` |
| Stock router IP | `192.168.10.1` |

✅ Installs with only a LAN cable (according to the app's data). No need to open the router.

> ⚠️ No internal structure check for this model: the app checks the official checksum and file name. Check the label carefully. Back up all MTD partitions first. The command uses -F, so the model must match exactly.

## Before you start

- A Windows 10 (1809+) or 11 PC, 64-bit
- An Ethernet cable
- Stable power (a UPS is better)
- Internet for downloading the files
- Windows **OpenSSH Client** for SSH features
- The stock firmware file and a settings backup

## Part A: open the app and pick the router

1. Download the app from GitHub Releases, install it and open it.
2. On Home, press **Install OpenWrt**.
3. Cable the PC to the router, power it on, then press **I connected the cable**.
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `COMFAST CF-E393AX`.
5. Press **Yes, it matches** only on an exact match. Otherwise stop.
6. Press **Back up now**. Stock firmware does not always allow a copy.
7. When the download and checksum check finish, open the installer.

Another way: go to **Advanced → Install Guide**, pick this model and press **1. Start install wizard**.

## Part B: this model's wizard

### 1. Download files

While online press Download and wait for ✔.

**If it fails:** Check internet and press again; unverified files are never used.

### 2. Way back to stock

Keep the stock firmware for the same version.

**If it fails:** If the page fails, download it in a browser.

### 3. Cable and model check

Cable from PC to a LAN port; Wi-Fi off. Stock page: 192.168.10.1

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.10.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 4. SSH connection

Turn stock SSH on, enter the password and press the button (192.168.10.1).

**If it fails:** Check that SSH is on, the password and the cable.

### 5. Install over SSH

Press the button; the app sends the file and runs the install command.

**If it fails:** Keep power on until the router restarts, then check status.

### 6. Official OpenWrt

Upload the sysupgrade file at 192.168.1.1 with Keep settings off.

**If it fails:** If the page does not open, wait a few minutes and replug the cable.

### 7. Check OpenWrt

After 3-5 minutes press Check.

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.1.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 8. Password and WiFi

Enter new passwords and Wi-Fi name, save, then plug in WAN.

**If it fails:** If Wi-Fi is missing, retry after 1 minute; use http://192.168.1.1 by cable.

## Model notes and steps

### Note 1

Check the label: model COMFAST CF-E393AX must match exactly.

### Note 2

No direct stock web upload is documented. Stock firmware is a custom OpenWrt snapshot at 192.168.10.1.

### Note 3

Open http://192.168.10.1/computer/login.html, then download the config backup from /computer/config.html.

### Note 4

Rename backup.file to backup.tar.gz, unpack it, clear the root password hash in etc/shadow (root::0:99999:7:::), repack etc/ as backup-ssh.tar.gz and rename it to backup-ssh.file.

### Note 5

Upload backup-ssh.file in the stock web page to enable SSH access on 192.168.10.1.

### Note 6

Connect by SSH (with legacy ssh-rsa options if needed) and back up all MTD partitions first.

### Note 7

Download the official squashfs-factory.bin and squashfs-sysupgrade.bin images.

### Note 8

Copy squashfs-factory.bin to /tmp/ over SCP and run sysupgrade -n -F /tmp/*squashfs-factory.bin. Wait until the LED stops flashing.

### Note 9

Connect to OpenWrt at 192.168.1.1 over SSH, copy squashfs-sysupgrade.bin and run sysupgrade to finish.

### Note 10

Not verified on real hardware.

## Check after install

- Wait 3-5 minutes and set the PC IP back to automatic.
- Open http://192.168.1.1 (user `root`, no password at first).
- Set a password at once, enable Wi-Fi, then plug the internet cable into WAN.
- Check the model name and OpenWrt version on the status page.

## Problems: errors and fixes

### SSH does not connect

- Check SSH is enabled in the stock page.
- Re-check username, password and IP.
- For `REMOTE HOST IDENTIFICATION HAS CHANGED`, if you reset or flashed it yourself, press **Forget old SSH key** on the Guide page.

### The stock page rejects the file

- Do not force it. Compare the hardware revision on the label and the stock firmware version.
- Download again in the app and use only the checksum-verified file.
- Newer stock firmware may have closed this route. Read the official device page.

### Login or upload page does not open

- Turn off PC Wi-Fi and VPN.
- Type the address with `http://` in a private window.
- If the password is lost, check the label or factory-reset the router.

### If it does not connect

- Check the cable is in a LAN port (not WAN); try another cable or port.
- Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled.
- Press Check status: the app tests the link to 192.168.10.1 itself (no CMD needed).
- Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### Common errors

| Problem | Fix |
|---|---|
| Download failed / internet problem | Press Download again when online. If the PC IP is fixed, set it to automatic first. |
| Checksum or image structure mismatch | Do not use the file. Check model and version and download again. |
| Wrong model | Stop. Pick the model on the sticker. Never force. |
| No adapter / IP does not change | Keep the cable in and the router on; click Yes when Windows asks. |
| TFTP will not start / router never asks | Check PC IP and file name, close other TFTP apps, allow this app in the firewall, repeat the Reset timing. |
| Router page does not open | Type the address with http://, try another browser or a private window. |
| Stock page rejects the file (e.g. error 18005) | Stop. Do not force another file; check version and stock firmware. |
| OpenWrt does not answer | Wait 5 minutes, PC IP automatic, replug, open http://192.168.1.1. Otherwise use Recovery below. |
| SSH: REMOTE HOST IDENTIFICATION HAS CHANGED | If you just flashed it, press 'Forget old SSH key' on the Guide page. |
| sysupgrade -T fails | The file is damaged or not for this router. Do not flash. |

## Recovery if bricked

Stay calm. If it may still be writing, wait 10 minutes. Then try in order: failsafe → recovery/TFTP → serial.

- No OpenWrt wiki device page exists; techdata lists recovery as see git-commit (d8f4453bf2de9fd9baf3d660ed12e0797ff2cfdb, unreadable via direct fetch here). Serial UART (115200 8N1) is available; open the commit URL in a browser to verify the official recovery method before attempting rescue. ⚠ Confirm your exact model and version before starting.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/hwdata/comfast/comfast_cf-e393ax>
- <https://lists.infradead.org/pipermail/lede-commits/2024-July/021717.html>
- <https://git.openwrt.org/9ac1523062a5818e566627ad4cbea6f3f5114387>
- <https://downloads.openwrt.org/releases/25.12.6/targets/mediatek/filogic/>
