# Buffalo WZR-600DHP — OpenWrt Install Guide

[বাংলা](../../bn/buffalo/buffalo-wzr-600dhp.md) · [All routers](../../README.md) · [Buffalo](../../brands/buffalo.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | One-button |
| Install route | ✅ LAN cable |
| Hardware revision | not recorded, check the label |
| RAM / Flash | 128 MB / 32 MB |
| OpenWrt target | `ath79/generic` |
| OpenWrt profile | `buffalo_wzr-600dhp` |
| Stock router IP | `192.168.11.1` |

✅ Installs with only a LAN cable (according to the app's data). No need to open the router.

> ⚠️ No internal structure check for this model: the app checks the official checksum and file name. Check the label carefully. Stop on Japanese units: they need a setting changed on a hidden maintenance page first, which this app does not do.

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `Buffalo WZR-600DHP`.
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

### 4. Upload firmware

Log in at 192.168.11.1 → Firmware Upgrade → the file the app supplies → Upgrade.

**If it fails:** If the page rejects the file, stop; even if it looks stuck, keep power on for 5 minutes.

### 5. Check OpenWrt

After 3-5 minutes press Check.

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.1.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 6. Password and WiFi

Enter new passwords and Wi-Fi name, save, then plug in WAN.

**If it fails:** If Wi-Fi is missing, retry after 1 minute; use http://192.168.1.1 by cable.

## Model notes and steps

### Note 1

Check the label: model Buffalo WZR-600DHP (shares FCC ID FDI-09101889-0 with WZR-HP-AG300H; note the C0 B# code next to the SSID sticker).

### Note 2

International version: follow the WZR-HP-AG300H OEM web upgrade at http://192.168.11.1 (Administration -&gt; Firmware Upgrade) to upload the official factory image, or use the bootloader TFTP recovery method (router 192.168.11.1, static ARP 02:aa:bb:cc:dd:20, PC 192.168.11.2, 4-second window about 10-20 seconds after power on, squashfs-tftp image).

### Note 3

Japanese version: open the hidden maintenance page http://192.168.11.1/cgi-bin/cgi?req=frm&frm=py-db/55debug.html (user bufpy, password otdpopy+&lt;admin password&gt;), run "ubootenv set accept_open_rt_fmt 1" and "reboot".

### Note 4

Japanese version: clear the browser cache, sign in at http://192.168.11.1 as bufpy, open Settings (管理設定) and upload an intermediate DD-WRT firmware first before flashing the OpenWrt factory image (as reported on the OpenWrt wiki).

### Note 5

Wait for the router to restart and obtain a new IP via DHCP. Do not cut power.

### Note 6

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

- Buffalo TFTP recovery: set PC IP to 192.168.11.2 (mask 255.255.255.0) and add a static ARP entry for 192.168.11.1 -&gt; 02:aa:bb:cc:dd:20. Power on the router and send the tftp image to 192.168.11.1 during the 4-second bootloader TFTP window (~10-20 s after power-on). Note: Japanese units may require accept_open_rt_fmt=1 via serial console or hidden debug page. ⚠ Confirm your exact model and version before starting.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/buffalo/wzr-600dhp>
- <https://openwrt.org/toh/buffalo/wzr-hp-ag300h>
- <https://downloads.openwrt.org/releases/25.12.3/targets/ath79/generic/>
