# ipTIME AX3000M — OpenWrt Install Guide

[বাংলা](../../bn/iptime/iptime-ax3000m.md) · [All routers](../../README.md) · [ipTIME](../../brands/iptime.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⛔ No checked method |
| Hardware revision | not recorded, check the label |
| RAM / Flash | 256 MB / 128 MB |
| OpenWrt target | `mediatek/filogic` |
| OpenWrt profile | `iptime_ax3000m` |

⛔ The app has no checked install method. Do not flash.

## ⛔ Do not flash

The app has no checked install steps for this model. Write nothing until you have confirmed the method on the official device page.

- Check the label: model ipTIME AX3000M must match exactly.
- Warning: this device has an A/B partition layout, and OpenWrt will panic on boot if installed to slot B.
- No checked source supports installing from the stock web page. Do not upload OpenWrt there.
- Download the official AX3000M factory image.
- Download the ipTIME recovery program (ipTIME Firmware Wizard(11ac)) from the ipTIME website.
- Press Reset, power on and wait more than 10 seconds until the CPU LED stops blinking.
- Connect a LAN port (for example LAN 1) to the PC, run the ipTIME recovery program and give it the factory image.
- Alternative: set PC IP to 192.168.0.100/24 and send the factory image via TFTP put to 192.168.0.1 using remote filename ipTIME_FIRM_WARE.
- Wait for the router to boot from the factory image. Do not cut power.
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

- Press and hold Reset while powering on for more than 10 seconds until the CPU LED stops blinking.
- Connect the PC to LAN Port 1 and set PC IP to 192.168.0.100/24.
- Use ipTIME Firmware Wizard or TFTP put of the factory image as extensionless ipTIME_FIRM_WARE.
- If TFTP recovery fails, connect serial UART (115200 8N1) at MT7981&gt; prompt and run tftpboot 0x46000000 initramfs-kernel.bin then bootm. Proceed carefully.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/iptime/ax3000m>
- <https://openwrt.org/toh/hwdata/iptime/iptime_ax3000m>
- <https://downloads.openwrt.org/releases/25.12.6/targets/mediatek/filogic/>
