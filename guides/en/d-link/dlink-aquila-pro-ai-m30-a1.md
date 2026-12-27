# D-Link AQUILA PRO AI M30 (A1) — OpenWrt Install Guide

[বাংলা](../../bn/d-link/dlink-aquila-pro-ai-m30-a1.md) · [All routers](../../README.md) · [D-Link](../../brands/d-link.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | One-button |
| Install route | ✅ LAN cable |
| Hardware revision | A1 |
| RAM / Flash | 512 MB / 128 MB |
| OpenWrt target | `mediatek/filogic` |
| OpenWrt profile | `dlink_aquila-pro-ai-m30-a1` |
| Stock router IP | `192.168.200.1` |
| PC IP to set | `192.168.200.10` |

✅ Installs with only a LAN cable (according to the app's data). No need to open the router.

> ⚠️ ⚠ When OpenWrt is up (192.168.1.1), do not cut power; flash the sysupgrade file from LuCI at once. The page can report success even when it failed; use Chrome. No internal structure check for this model: the app checks the official checksum and file name. Check the label carefully.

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `D-Link AQUILA PRO AI M30 (A1)`.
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

Cable from PC to a LAN port; Wi-Fi off. Stock page: 192.168.200.1

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.200.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 4. Set PC IP

Choose the adapter, press Set IP, click Yes. PC IP: 192.168.200.10

**If it fails:** If it does not change, run as administrator or set it by hand in ncpa.cpl.

### 5. Upload firmware

D-Link recovery web GUI: set PC IP to 192.168.200.10/24, hold Reset while powering on until the LED blinks red, and open http://192.168.200.1/ in a Chromium-based browser. Upload squashfs-recovery.bin, wait for initramfs/failsafe at 192.168.1.1, then flash squashfs-sysupgrade.bin; UART TFTP (115200 8N1, U-Boot menu 7, IP 192.168.200.2) is also supported. ⚠ Confirm your exact model and version before starting. Choose the file at 192.168.200.1 and press Upload.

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

Check the label: M30, revision A1.

### Note 2

Back up every partition first, especially Factory/ART.

### Note 3

Power on while holding Reset to start the recovery web page, then open http://192.168.200.1 in Chrome.

### Note 4

Upload the official squashfs-recovery image. The page reports success even when it failed.

### Note 5

After OpenWrt starts, flash the official squashfs-sysupgrade image.

## Check after install

- Wait 3-5 minutes and set the PC IP back to automatic.
- Open http://192.168.1.1 (user `root`, no password at first).
- Set a password at once, enable Wi-Fi, then plug the internet cable into WAN.
- Check the model name and OpenWrt version on the status page.

## Problems: errors and fixes

### The router never asks for the file

- In `ncpa.cpl`, check the PC IP and mask match the table above.
- Check the cable is in the port named in the steps.
- If Windows Firewall asks, click **Allow access**; close other TFTP programs and pause third-party antivirus firewalls.
- Power the router fully off and repeat the Reset timing.
- A simple switch between PC and router can help, because the PC link then stays up while the router boots.

### File was sent but the router does not come up

- Keep power on for at least 5 minutes.
- Then set the PC IP to automatic and open http://192.168.1.1.
- If it still does not open, go to Recovery below.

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
- Press Check status: the app tests the link to 192.168.200.1 itself (no CMD needed).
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

- D-Link recovery web GUI: set PC IP to 192.168.200.10/24, hold Reset while powering on until the LED blinks red, and open http://192.168.200.1/ in a Chromium-based browser. Upload squashfs-recovery.bin, wait for initramfs/failsafe at 192.168.1.1, then flash squashfs-sysupgrade.bin; UART TFTP (115200 8N1, U-Boot menu 7, IP 192.168.200.2) is also supported. ⚠ Confirm your exact model and version before starting.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/d-link/aquila_pro_ai_m30_a1>
