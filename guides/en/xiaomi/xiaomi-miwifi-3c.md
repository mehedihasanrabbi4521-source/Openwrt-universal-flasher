# Xiaomi MiWiFi 3C — OpenWrt Install Guide

[বাংলা](../../bn/xiaomi/xiaomi-miwifi-3c.md) · [All routers](../../README.md) · [Xiaomi](../../brands/xiaomi.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ✅ LAN cable |
| Hardware revision | not recorded, check the label |
| RAM / Flash | 64 MB / 16 MB |
| OpenWrt target | `ramips/mt76x8` |
| OpenWrt profile | `xiaomi_miwifi-3c` |
| Stock router IP | `192.168.31.1` |

✅ Installs with only a LAN cable (according to the app's data). No need to open the router.

> ⚠️ MIWIFI-3C only; check the label. ⚠ Opening SSH/Telnet uses a community exploit, not an official method; do not force it if it fails. Back up Factory/ART first.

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `Xiaomi MiWiFi 3C`.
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

Cable from PC to a LAN port; Wi-Fi off. Stock page: 192.168.31.1

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.31.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 4. SSH connection

Turn stock SSH on, enter the password and press the button (192.168.31.1).

**If it fails:** Check that SSH is on, the password and the cable.

### 5. Install over SSH

Press the button; the app sends the file and runs the install command.

**If it fails:** Keep power on until the router restarts, then check status.

### 6. Check OpenWrt

After 3-5 minutes press Check.

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.1.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 7. Password and WiFi

Enter new passwords and Wi-Fi name, save, then plug in WAN.

**If it fails:** If Wi-Fi is missing, retry after 1 minute; use http://192.168.1.1 by cable.

## Model notes and steps

### Note 1

Check the label: model and hardware version must match exactly.

### Note 2

Keep the maker's stock software from their website so you can go back. This app cannot back up the stock system here.

### Note 3

Stock firmware has no SSH. Before you start, get the unofficial third-party tool OpenWRTInvasion from https://github.com/acecilia/OpenWRTInvasion and run it to open access.

### Note 4

Download the official sysupgrade image.

### Note 5

Connect by SSH to 192.168.31.1 (user root, password root) and send the sysupgrade image to /tmp.

### Note 6

Run: nvram set uart_en=1; nvram set flag_last_success=1; nvram set boot_wait=on; nvram set flag_try_sys2_failed=1; nvram commit

### Note 7

Run: mtd erase OS1; mtd erase OS2; mtd -r write /tmp/openwrt-ramips-mt76x8-xiaomi_miwifi-3c-squashfs-sysupgrade.bin OS1 (use the exact name of the file you sent).

### Note 8

Wait for the router to restart. Do not cut power.

### Note 9

Not tested on real hardware.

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
- Press Check status: the app tests the link to 192.168.31.1 itself (no CMD needed).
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

- No tested recovery method is recorded in this app for this model. Keep the maker's stock firmware and read the linked OpenWrt source before installing.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/xiaomi/mir3c>
- <https://git.openwrt.org/?p=openwrt/openwrt.git;a=commit;h=3c97fb4346d11ab3e7cc453ffd7b66b4b9140aec>
