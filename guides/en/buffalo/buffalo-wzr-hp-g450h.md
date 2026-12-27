# Buffalo WZR-HP-G450H — OpenWrt Install Guide

[বাংলা](../../bn/buffalo/buffalo-wzr-hp-g450h.md) · [All routers](../../README.md) · [Buffalo](../../brands/buffalo.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⚠ Needs OpenWrt/SSH first |
| Hardware revision | not recorded, check the label |
| RAM / Flash | 64 MB / 32 MB |
| OpenWrt target | `ath79/generic` |
| OpenWrt profile | `buffalo_wzr-hp-g450h` |
| Stock router IP | `192.168.11.1` |

⚠ This model needs OpenWrt or SSH access already in place.

> ⚠️ No internal structure check for this model: the app checks the official checksum and file name. Check the label carefully. Only if the router already runs DD-WRT with SSH on. It does not work on Buffalo stock.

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `Buffalo WZR-HP-G450H`.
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

Cable from PC to a LAN port; Wi-Fi off. Stock page: 192.168.11.1

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.11.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 4. SSH connection

Turn stock SSH on, enter the password and press the button (192.168.11.1).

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

Check the label: model Buffalo WZR-HP-G450H v1 must match exactly.

### Note 2

The official OpenWrt wiki does not list an OEM web-upload method for this model. It documents TFTP recovery, DD-WRT migration via SSH/Telnet, and serial console recovery.

### Note 3

TFTP recovery (from wiki): set the PC to 192.168.11.2, add a static ARP entry for 192.168.11.1 with MAC 02:aa:bb:cc:dd:23, and send the image during the bootloader's 4-second window (the wiki page does not specify an exact renamed filename or window start time).

### Note 4

From DD-WRT (from wiki): enable SSH or Telnet, copy the squashfs-sysupgrade image to /tmp, and run mtd -r write &lt;image&gt; linux.

### Note 5

Read the official OpenWrt wiki page carefully before attempting either method.

### Note 6

Not verified on real hardware.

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
- Press Check status: the app tests the link to 192.168.11.1 itself (no CMD needed).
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

- TFTP recovery: set PC IP to 192.168.11.2, add static ARP 192.168.11.1 -&gt; 02:aa:bb:cc:dd:23, and send the image during the 4-second boot window. Serial recovery: connect 3.3V UART (115200 8N1), press Ctrl+C for ar7240&gt;, load image via TFTP to 0x81f00000, erase BF060000 BEFFFFFF, cp.b to BF060000, and bootm BF060000. ⚠ Confirm your exact model and version before starting.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/buffalo/wzr-hp-g450h>
- <https://downloads.openwrt.org/releases/25.12.3/targets/ath79/generic/>
