# TP-Link CPE210 (v3) — OpenWrt Install Guide

[বাংলা](../../bn/tp-link/tplink-cpe210-v3.md) · [All routers](../../README.md) · [TP-Link](../../brands/tp-link.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | One-button |
| Install route | ✅ LAN cable |
| Hardware revision | v3 |
| RAM / Flash | 64 MB / 8 MB |
| OpenWrt target | `ath79/generic` |
| OpenWrt profile | `tplink_cpe210-v3` |
| Stock router IP | `192.168.0.254` |
| PC IP to set | `192.168.0.100` |
| File name the router expects | `firmware.bin` |

✅ Installs with only a LAN cable (according to the app's data). No need to open the router.

> ⚠️ v3 only; check the label. This device usually gives the PC no address, so do the IP step. Cable the PC to the PoE adapter's LAN port. Newer stock firmware may refuse the file. If it does, stop; do not force another file.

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `TP-Link CPE210 (v3)`.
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

### 3. Set PC IP

Choose the adapter, press Set IP, click Yes. PC IP: 192.168.0.100

**If it fails:** If it does not change, run as administrator or set it by hand in ncpa.cpl.

### 4. Cable and model check

Cable from PC to a LAN port; Wi-Fi off. Stock page: 192.168.0.254

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.0.254 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 5. Upload firmware

Log in at 192.168.0.254 → Firmware Upgrade → the file the app supplies → Upgrade.

**If it fails:** If the page rejects the file, stop; even if it looks stuck, keep power on for 5 minutes.

### 6. Restore PC IP

Press Restore IP.

**If it fails:** ncpa.cpl → IPv4 → Obtain automatically.

### 7. Check OpenWrt

After 3-5 minutes press Check.

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.1.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 8. Password and WiFi

Enter new passwords and Wi-Fi name, save, then plug in WAN.

**If it fails:** If Wi-Fi is missing, retry after 1 minute; use http://192.168.1.1 by cable.

## Model notes and steps

### Note 1

Check the label: model and hardware version must match exactly.

### Note 2

Back up every partition first, especially Factory/ART.

### Note 3

Download the official CPE210 v3 factory image.

### Note 4

Open the stock web page, go to the firmware upgrade screen and upload the factory image.

### Note 5

If the web page rejects the file, stop and read the OpenWrt device page. Do not force it.

### Note 6

Wait for the router to restart. Do not cut power.

### Note 7

After the restart, open http://192.168.1.1.

### Note 8

Not verified on real hardware.

## Check after install

- Wait 3-5 minutes and set the PC IP back to automatic.
- Open http://192.168.1.1 (user `root`, no password at first).
- Set a password at once, enable Wi-Fi, then plug the internet cable into WAN.
- Check the model name and OpenWrt version on the status page.

## Problems: errors and fixes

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
- Press Check status: the app tests the link to 192.168.0.254 itself (no CMD needed).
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

- TFTP recovery: set the PC to 192.168.0.100, rename the factory image to recovery.bin and serve it by TFTP. Hold Reset while powering on for about 4 to 5 seconds, then release. The router uses 192.168.0.254.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://git.openwrt.org/5ec205d7ac00de89510a6e71055d45aa57b705e1>
- <https://downloads.openwrt.org/releases/25.12.3/targets/ath79/generic/>
