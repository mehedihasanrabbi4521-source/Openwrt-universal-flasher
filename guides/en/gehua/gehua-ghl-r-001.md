# Gehua GHL-R-001 — OpenWrt Install Guide

[বাংলা](../../bn/gehua/gehua-ghl-r-001.md) · [All routers](../../README.md) · [Gehua](../../brands/gehua.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⛔ No checked method |
| Hardware revision | not recorded, check the label |
| RAM / Flash | not recorded / not recorded |
| OpenWrt target | `ramips/mt7621` |
| OpenWrt profile | `gehua_ghl-r-001` |

⛔ The app has no checked install method. Do not flash.

## ⛔ Do not flash

The app has no checked install steps for this model. Write nothing until you have confirmed the method on the official device page.

- Check the label: model and hardware version must match exactly.
- Back up every partition first, especially Factory/ART.
- In the app terminal connect by telnet to 192.168.9.1 port 2317, user root, password admin.
- Download the official sysupgrade image for this exact model.
- Put the image on a FAT32 USB drive plugged into the router, or fetch it with wget.
- Run mtd write /path/to/openwrt.bin firmware with the real path, then reboot.
- The linked OpenWrt commit is the source. Read it before you write anything; type its commands exactly.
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

> The app has no checked recovery method for this model. Flash nothing by guesswork.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://github.com/openwrt/openwrt/commit/5580a9dd314be953fdac9827d7819058af9bea20>
- <https://downloads.openwrt.org/releases/25.12.6/targets/ramips/mt7621/>
