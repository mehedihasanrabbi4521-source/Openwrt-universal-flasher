# Ruijie RG-EW1300G (snapshot only) (v1) — OpenWrt Install Guide

[বাংলা](../../bn/ruijie/ruijie-rg-ew1300g-v1.md) · [All routers](../../README.md) · [Ruijie](../../brands/ruijie.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⚠ Serial may be needed |
| Hardware revision | v1 |
| RAM / Flash | 128 MB / 16 MB |
| OpenWrt target | `ramips/mt7621` |
| OpenWrt profile | `ruijie_rg-ew1300g-v1` |

⚠ LAN cable alone is not enough or not certain: a serial (USB-TTL) adapter is or may be needed. Beginners should not do this model.

> ⚠️ Needs serial (USB-TTL)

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `Ruijie RG-EW1300G (snapshot only) (v1)`.
5. Press **Yes, it matches** only on an exact match. Otherwise stop.
6. Press **Back up now**. Stock firmware does not always allow a copy.
7. When the download and checksum check finish, open the installer.

Another way: go to **Advanced → Install Guide**, pick this model and press **1. Start install wizard**.

## Part B: install steps

### 1.

Warning: this profile lists a sysupgrade image, not a factory image. Do not upload it in the stock web page. Use only the method on the official device page.

- While online press Download; continue only after the checksum is verified.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

### 2.

Check the label: model and hardware version must match exactly.

- Turn the router over; model and Ver/HW must match exactly. If not, stop.

### 3.

Keep the maker's stock software from their website so you can go back. This app cannot back up the stock system here.

- Save the stock settings backup; on OpenWrt/initramfs back up every partition with the app.

### 4.

No stable OpenWrt release has this model yet. The image is only in development snapshots, without the web page (LuCI).

- Open the router address (see Router Detection in the app), log in and go to the page the step names.
- In the app: press 'Open router page'.

### 5.

Open the case and connect a 3.3V USB-TTL adapter to GND, TX and RX only. Do not connect VCC. Serial speed: 57600 8N1.

- Do exactly what the step says; if unclear, do not continue.

### 6.

Connect the PC to a LAN port of the router with a cable.

- Do exactly what the step says; if unclear, do not continue.

### 7.

Download the official sysupgrade image from the snapshot folder downloads.openwrt.org/snapshots/targets/ramips/mt7621/.

- While online press Download; continue only after the checksum is verified.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

### 8.

Open the serial console, power on the router and press 2 repeatedly to catch the bootloader option.

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 9.

Enter the router IP, the TFTP server IP (your PC) and the image file name; serve that file from the TFTP server.

- Start the app's TFTP server, then power on the router holding the button the step names.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

### 10.

Wait for the router to restart into OpenWrt. Do not cut power.

- Do exactly what the step says; if unclear, do not continue.

### 11.

Not tested on real hardware.

- Do exactly what the step says; if unclear, do not continue.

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
- Press Check status: the app tests the link to the IP in the step itself (no CMD needed).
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

- Open the serial console at 57600, press 2 at power-on and send a correct image by TFTP again.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://git.openwrt.org/openwrt%2Fopenwrt/commit/?id=d8411793750614a01f40933bb6f1a32c5a68fe64>
