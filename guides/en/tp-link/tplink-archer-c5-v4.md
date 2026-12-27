# TP-Link Archer C5 (v4) — OpenWrt Install Guide

[বাংলা](../../bn/tp-link/tplink-archer-c5-v4.md) · [All routers](../../README.md) · [TP-Link](../../brands/tp-link.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | One-button |
| Install route | ✅ LAN cable |
| Hardware revision | v4 |
| RAM / Flash | 64 MB / 8 MB |
| OpenWrt target | `ramips/mt7620` |
| OpenWrt profile | `tplink_archer-c5-v4` |
| Stock router IP | `192.168.0.1` |
| PC IP to set | `192.168.0.66` |
| File name the router expects | `tp_recovery.bin` |

✅ Installs with only a LAN cable (according to the app's data). No need to open the router.

> ⚠️ Boot loaders older than April 2019 can have broken TFTP; those need serial access.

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `TP-Link Archer C5 (v4)`.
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

Cable from PC to a LAN port; Wi-Fi off. Stock page: 192.168.0.1

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.0.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 4. IP and TFTP

PC IP 192.168.0.66, file tp_recovery.bin; press the button and click Yes.

**If it fails:** Allow in firewall, close other TFTP apps, keep cable in and router on.

### 5. Flash

App button first, then: Turn the router off. Keep the cable in a LAN port. Hold Reset, power on, hold until the WPS LED turns on, then release. Touch nothing for 5 minutes.

**If it fails:** If the router never asked for the file, power off and repeat the Reset timing.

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

Check the label: model TP-Link Archer C5 hardware revision v4 must match exactly (MediaTek SoC, unlike v1/v2).

### Note 2

Installation through the stock web page is not documented on the OpenWrt wiki; use TFTP recovery or serial console instead.

### Note 3

Download the official tftp-recovery image and rename it to tp_recovery.bin.

### Note 4

Set the PC to 192.168.0.66 with mask 255.255.255.0, connect to a LAN port (1-4), and serve tp_recovery.bin over TFTP.

### Note 5

Hold the Reset button while powering on until the WPS LED turns on (note: some older bootloaders have broken TFTP and require serial console with test.bin at 192.168.0.225).

### Note 6

Wait for the router to restart. Do not cut power.

### Note 7

Not verified on real hardware.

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

### If it does not connect

- Check the cable is in a LAN port (not WAN); try another cable or port.
- Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled.
- Press Check status: the app tests the link to 192.168.0.1 itself (no CMD needed).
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

- TFTP recovery: set PC IP to 192.168.0.66, rename the tftp-recovery image to tp_recovery.bin, and connect to LAN 1-4. Hold Reset while powering on until the WPS LED (two arrows) turns on. Warning: pre-April 2019 bootloaders (e.g. HU 181119, ES 190115) have broken TFTP recovery; use serial UART (115200 8N1, 3.3V) with TFTP at 192.168.0.225 (press 4 at boot). If flashing stock via TFTP, strip the first 512 bytes as documented on the wiki. Proceed carefully.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/tp-link/archer_c5_v4>
- <https://openwrt.org/toh/hwdata/tp-link/tp-link_archer_c5_v4>
