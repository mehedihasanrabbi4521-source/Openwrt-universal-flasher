# ASUS 4G-AX56 — OpenWrt Install Guide

[বাংলা](../../bn/asus/asus-4g-ax56.md) · [All routers](../../README.md) · [ASUS](../../brands/asus.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⛔ No checked method |
| Hardware revision | not recorded, check the label |
| RAM / Flash | 512 MB / 128 MB |
| OpenWrt target | `ramips/mt7621` |
| OpenWrt profile | `asus_4g-ax56` |

⛔ The app has no checked install method. Do not flash.

## ⛔ Do not flash

The app has no checked install steps for this model. Write nothing until you have confirmed the method on the official device page.

- Check the label: model ASUS 4G-AX56 (A1) must match exactly.
- Installation via the ASUS OEM web interface is not supported. Do not upload OpenWrt there.
- Download the official factory image.
- Option 1 (SSH): enable SSH in Administration settings, copy the factory image to /tmp, verify it, and run mtd-write to the Kernel partition (not firmware), then reboot.
- Option 2 (ASUS Rescue Mode): set PC to 192.168.1.10/24, hold Reset while powering on until the power LED flashes slowly, and send the image to 192.168.1.1 via ASUS Rescue / TFTP.
- Warning: do not run fw_setenv to repair a non-booting device on this board.
- Not verified on real hardware.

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

- ASUS Rescue Mode: power off the router, hold Reset and power it on until the power LED flashes slowly, then release.
- Set the PC to 192.168.1.10 (mask 255.255.255.0) and connect by cable to a LAN port.
- Send the firmware image to 192.168.1.1 using ASUS Rescue / TFTP.
- Warning: do not run fw_setenv to repair a non-booting device on this board.
- ⚠ Confirm your exact model and version before starting.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/asus/4g-ax56>
- <https://openwrt.org/toh/hwdata/asus/asus_4g-ax56>
- <https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/>
