# ALLNET ALL-WAP02860AC — OpenWrt Install Guide

[বাংলা](../../bn/allnet/allnet-all-wap02860ac.md) · [All routers](../../README.md) · [ALLNET](../../brands/allnet.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⚠ Serial may be needed |
| Hardware revision | not recorded, check the label |
| RAM / Flash | 128 MB / 16 MB |
| OpenWrt target | `ath79/generic` |
| OpenWrt profile | `allnet_all-wap02860ac` |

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `ALLNET ALL-WAP02860AC`.
5. Press **Yes, it matches** only on an exact match. Otherwise stop.
6. Press **Back up now**. Stock firmware does not always allow a copy.
7. When the download and checksum check finish, open the installer.

Another way: go to **Advanced → Install Guide**, pick this model and press **1. Start install wizard**.

## Part B: install steps

### 1.

Check the label: model and hardware version must match exactly.

- Turn the router over; model and Ver/HW must match exactly. If not, stop.

### 2.

Keep the maker's stock software from their website so you can go back. This app cannot back up the stock system here.

- Save the stock settings backup; on OpenWrt/initramfs back up every partition with the app.

### 3.

Open the case and connect a 3.3V USB-TTL adapter to GND, TX and RX only. Do not connect VCC.

- Do exactly what the step says; if unclear, do not continue.

### 4.

Download the official initramfs image.

- While online press Download; continue only after the checksum is verified.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

### 5.

Set the PC to 192.168.1.2 with mask 255.255.255.0 and connect the cable to a LAN port.

- ncpa.cpl → Ethernet → Properties → IPv4 → IP 192.168.1.2, mask 255.255.255.0. Or use the app's IP button.
- In the app: press 'Set PC IP'.

### 6.

Rename it to openwrt.bin and serve it from the TFTP server.

- While online press Download; continue only after the checksum is verified.
- File name exactly: openwrt.bin
- Start the app's TFTP server, then power on the router holding the button the step names.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

### 7.

Open the serial console at 115200 8N1, power on the router and press any key to stop autoboot.

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 8.

Serial console command: setenv failsafe_boot bootm 0x9f0a0000

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 9.

Serial console command: saveenv

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 10.

Serial console command: setenv ipaddr 192.168.1.1

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 11.

Serial console command: setenv serverip 192.168.1.2

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 12.

Serial console command: tftpboot 0x81000000 openwrt.bin

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 13.

Serial console command: bootm 0x81000000

- Open the case, 3.3 V USB-TTL: TX→RX, RX→TX, GND→GND; do not connect VCC. Take the baud rate from the device page.
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 14.

Wait for OpenWrt to start from RAM (about 2 minutes).

- Do exactly what the step says; if unclear, do not continue.

### 15.

Set the PC network back to automatic (DHCP) and keep the cable in a LAN port.

- Do exactly what the step says; if unclear, do not continue.

### 16.

Install the sysupgrade image from the running initramfs.

- While online press Download; continue only after the checksum is verified.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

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

- No tested recovery method is recorded in this app for this model. Keep the maker's stock firmware and read the linked OpenWrt source before installing.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://git.openwrt.org/ebf71533f9123d9ca182154a55af5e2904460a25>
