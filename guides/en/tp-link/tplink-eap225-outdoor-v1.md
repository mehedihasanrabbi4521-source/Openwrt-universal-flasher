# TP-Link EAP225-Outdoor (v1) — OpenWrt Install Guide

[বাংলা](../../bn/tp-link/tplink-eap225-outdoor-v1.md) · [All routers](../../README.md) · [TP-Link](../../brands/tp-link.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | One-button |
| Install route | ✅ LAN cable |
| Hardware revision | v1 |
| RAM / Flash | 128 MB / 16 MB |
| OpenWrt target | `ath79/generic` |
| OpenWrt profile | `tplink_eap225-outdoor-v1` |
| Stock router IP | `192.168.0.254` |
| PC IP to set | `192.168.0.100` |
| File name the router expects | `factory.bin` |

✅ Installs with only a LAN cable (according to the app's data). No need to open the router.

> ⚠️ v1 only; check the label. Cable the PC to the PoE adapter's LAN port. If it is managed by an Omada controller, reset it first. On stock 5.1.1 update to 5.1.11 first (flashing directly bricks it). Stop on v3.20 units with stock 5.2.4+.

> ⚠️ May need serial (USB-TTL)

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `TP-Link EAP225-Outdoor (v1)`.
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

### 3. Set PC IP

Choose the adapter, press Set IP, click Yes. PC IP: 192.168.0.100

**If it fails:** If it does not change, run as administrator or set it by hand in ncpa.cpl.

### 4. Cable and model check

Cable from PC to a LAN port; Wi-Fi off. Stock page: 192.168.0.254

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.0.254 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 5. Unlock over SSH

On the stock page open Management → SSH, enable SSH Login and Save. Then enter username and password and press the button.

**If it fails:** Check SSH is on and the password. If the key changed, forget the old SSH key on the Guide page.

### 6. Upload firmware

Log in at 192.168.0.254 → Firmware Upgrade → the file the app supplies → Upgrade.

**If it fails:** If the page rejects the file, stop; even if it looks stuck, keep power on for 5 minutes.

### 7. Restore PC IP

Press Restore IP.

**If it fails:** ncpa.cpl → IPv4 → Obtain automatically.

### 8. Check OpenWrt

After 3-5 minutes press Check.

**If it fails:** Check the cable is in a LAN port (not WAN); try another cable or port. Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled. Press Check status: the app tests the link to 192.168.1.1 itself (no CMD needed). Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

### 9. Password and WiFi

Enter new passwords and Wi-Fi name, save, then plug in WAN.

**If it fails:** If Wi-Fi is missing, retry after 1 minute; use http://192.168.1.1 by cable.

## Model notes and steps

### Note 1

Check the label: model TP-Link EAP225-Outdoor v1 must match exactly (powered by 802.3af/at PoE 48V DC only).

### Note 2

Enable SSH in the EAP225 web UI (DHCP IP or fallback 192.168.0.254), connect via SSH with legacy ssh-rsa options, and run cliclientd stopcs to disable Firmware Signature Check.

### Note 3

Rename the official factory image to a short name (&lt;63 characters) and upload it in the web UI only after cliclientd stopcs succeeds.

### Note 4

Newer EAP225-Outdoor v3.20 units with stock firmware 5.2.4+ block cliclientd stopcs and web flashing and require UART serial; v5.1.1 bricks on direct flash (upgrade to v5.1.11 first).

### Note 5

Wait for the router to restart. Do not cut power.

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
- Press Check status: the app tests the link to 192.168.0.254 itself (no CMD needed).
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

- OpenWrt failsafe mode: set PC IP to 192.168.1.100/24, power cycle the AP, and press Reset 4 times/sec when the LED flashes slowly until it flashes fast. SSH to root@192.168.1.1 and run firstboot && reboot now to restore default OpenWrt settings. Stock U-Boot does not include Reset-button TFTP recovery; if bricked, use serial UART (115200 8N1, do not connect VCC) + TFTP initramfs. Proceed carefully.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/tp-link/eap225>
- <https://openwrt.org/toh/hwdata/tp-link/tp-link_eap225-outdoor_v1>
- <https://downloads.openwrt.org/releases/25.12.2/targets/ath79/generic/>
