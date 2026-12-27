# Xiaomi Redmi Router AC2100 (RM2100) — OpenWrt Install Guide

[বাংলা](../../bn/xiaomi/xiaomi-redmi-router-ac2100.md) · [All routers](../../README.md) · [Xiaomi](../../brands/xiaomi.md) · [All errors and fixes](../../troubleshooting-en.md)

> ⚠️ This guide has not been tested on real hardware. A wrong file or power loss can permanently brick the router. Use at your own risk.

## At a glance

| Item | Value |
|---|---|
| Level in the app | Guided |
| Install route | ⚠ Needs OpenWrt/SSH first |
| Hardware revision | RM2100 |
| RAM / Flash | 128 MB / 128 MB |
| OpenWrt target | `ramips/mt7621` |
| OpenWrt profile | `xiaomi_redmi-router-ac2100` |

⚠ This model needs OpenWrt or SSH access already in place.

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
4. Read the model and Ver/HW on the sticker. Press **Choose my model** and pick `Xiaomi Redmi Router AC2100 (RM2100)`.
5. Press **Yes, it matches** only on an exact match. Otherwise stop.
6. Press **Back up now**. Stock firmware does not always allow a copy.
7. When the download and checksum check finish, open the installer.

Another way: go to **Advanced → Install Guide**, pick this model and press **1. Start install wizard**.

## Part B: install steps

### 1.

Warning: this profile lists a sysupgrade image, not a factory image. Do not upload it in the stock web page. Use only the method on the official device page.

- While online press Download; continue only after the checksum is verified.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

### 2.

Check the label: model and hardware version must match exactly.

- Turn the router over; model and Ver/HW must match exactly. If not, stop.

### 3.

This guide needs a router that already runs OpenWrt, or SSH access you already have. The app does not unlock Xiaomi stock firmware; for that, read the official OpenWrt device page and stop here.

- Do exactly what the step says; if unclear, do not continue.

### 4.

Turn PC Wi-Fi off, cable the PC to a router LAN port, then log in by SSH as root.

- In the app's Terminal: ssh root@&lt;IP from the step&gt; (fresh OpenWrt: 192.168.1.1, no password).
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 5.

By SSH run cat /tmp/sysinfo/board_name and cat /proc/mtd. The board name must be this model. Back up the partitions, especially Factory, before writing.

- Save the stock settings backup; on OpenWrt/initramfs back up every partition with the app.
- In the app's Terminal: ssh root@&lt;IP from the step&gt; (fresh OpenWrt: 192.168.1.1, no password).
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 6.

Download the official sysupgrade image for this exact model.

- While online press Download; continue only after the checksum is verified.
- In the app: press 'Start install wizard'; download, upload and TFTP are there.

### 7.

Only if OpenWrt is already running: copy the file with "Send file by SSH", then by SSH run sysupgrade -T /tmp/FILE with the real file name. On stock firmware, stop and use the official device page.

- In the app's Terminal: ssh root@&lt;IP from the step&gt; (fresh OpenWrt: 192.168.1.1, no password).
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 8.

If the test shows no error, run sysupgrade -n /tmp/FILE by SSH. It erases settings. Do not cut power for 5 minutes.

- In the app's Terminal: ssh root@&lt;IP from the step&gt; (fresh OpenWrt: 192.168.1.1, no password).
- In the app: open 'SSH terminal' (for serial choose serial under More).

### 9.

After the restart, open http://192.168.1.1 and set a password.

- Open http://192.168.1.1, log in and go to the page the step names.
- In the app: press 'Open router page'.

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

- Return to stock needs a PXE/TFTP server that serves the stock image. This app does not provide PXE.
- Hold Reset, power on, wait for the flashing amber LED, then release.
- Wait until the status LED changes from flashing amber to white.

## What can brick it

- A file for another model or hardware version.
- The wrong file type (sysupgrade instead of factory, or the reverse).
- Power loss, unplugging or pressing Reset while it writes.
- A file that fails its checksum, or forcing with sysupgrade -F.
- Writing or erasing the bootloader or ART/factory partitions.
- Sending a stock file with 'boot' in its name by TFTP as it is.

## Official and source links

- <https://openwrt.org/toh/xiaomi/xiaomi_redmi_router_ac2100>
- <https://openwrt.org/toh/hwdata/xiaomi/xiaomi_redmi_router_ac2100>
- <https://git.openwrt.org/?p=openwrt/openwrt.git;a=commit;h=f3792690c4f0567a8965d82898295b9d50c3bb7e>
- <https://openwrt.org/toh/xiaomi/start>
