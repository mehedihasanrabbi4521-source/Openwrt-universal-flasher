# TP-Link EAP225 (v1) — OpenWrt Install Guide

[বাংলা](../../bn/tp-link/tplink-eap225-v1.md) · [All routers](../../README.md) · [TP-Link](../../brands/tp-link.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⛔ No checked method |
| Hardware revision | v1 |
| RAM / Flash | 128 MB / 16 MB |
| OpenWrt target | `ath79/generic` |
| OpenWrt profile | `tplink_eap225-v1` |

⛔ The app has no checked install method. Do not flash.

## ⛔ Do not flash

The app has no checked install steps for this model. Write nothing until you have confirmed the method on the official device page.

- Check the label: model TP-Link EAP225 hardware revision v1 (or v2) must match exactly.
- EAP225 v1/v2 cannot flash OpenWrt directly from arbitrary stock firmware; upgrade stock firmware to v1.4.0 first.
- Follow the OpenWrt wiki SSH and malformed-username patch procedure (requires legacy RSA &lt;=1024-bit SSH client options) before flashing the factory image.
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

- OpenWrt failsafe mode: set PC IP to 192.168.1.100/24, power cycle the AP, and press the reset/home button 4 times/sec when the LED flashes slowly.
- Once the LED flashes fast, SSH to root@192.168.1.1 and run firstboot && reboot now.
- For bootloader-level debrick, open the unit and use serial UART + TFTP initramfs recovery. Proceed carefully.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/tp-link/eap225>
- <https://openwrt.org/toh/hwdata/tp-link/tp-link_eap225_v1>
- <https://downloads.openwrt.org/releases/25.12.2/targets/ath79/generic/>
