# Ruijie RG-EW1200G PRO (v1.1) — OpenWrt Install Guide

[বাংলা](../../bn/ruijie/ruijie-rg-ew1200g-pro-v11.md) · [All routers](../../README.md) · [Ruijie](../../brands/ruijie.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⛔ No checked method |
| Hardware revision | v1.1 |
| RAM / Flash | 128 MB / 16 MB |
| OpenWrt target | `ramips/mt7621` |
| OpenWrt profile | `ruijie_rg-ew1200g-pro-v1.1` |

⛔ The app has no checked install method. Do not flash.

## ⛔ Do not flash

The app has no checked install steps for this model. Write nothing until you have confirmed the method on the official device page.

- Only hardware version v1.1 is supported. Comments report that other versions (for example v1.4) do not boot. Do not flash until you confirm the label says v1.1.
- Keep the maker's stock software from their website so you can go back. This app cannot back up the stock system here.
- The stock system has no official way to install OpenWrt. The contributor first got a root shell with a third-party method; read the source commit.
- The source writes a file it calls factory.bin, but OpenWrt's current build does not publish a factory file for this model. So the app gives no write command here.
- Read the device page and the source commit fully before doing anything, or ask on the OpenWrt forum.
- Not tested on real hardware.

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

- To go back, the source writes the .bin from Ruijie's firmware archive to the firmware partition, then does a factory reset with the Reset button. Read the linked page first.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://git.openwrt.org/openwrt%2Fopenwrt/commit/?id=0f0aadcff4f1a1853e3dfe6bad707383a3acd1c4>
- <https://openwrt.org/toh/ruijie/rg-ew1200g_pro_v1.1>
