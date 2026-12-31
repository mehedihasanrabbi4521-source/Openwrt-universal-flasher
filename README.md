<div align="center">

<img src="assets/banner.svg" width="100%" alt="OpenWrt Universal Flasher: OpenWrt firmware installer for Windows">

# OpenWrt Universal Flasher

### OpenWrt Firmware Installer and Router Toolkit for Windows

*Identify. Verify. Flash with care.*

<a href="https://github.com/mehedihasanrabbi4521-source/Openwrt-universal-flasher/releases/latest"><img src="https://img.shields.io/github/v/release/mehedihasanrabbi4521-source/Openwrt-universal-flasher?style=for-the-badge&label=DOWNLOAD&color=16A34A" alt="Download the latest version"></a>
<img src="https://img.shields.io/badge/PLATFORM-Windows_10_%7C_11-2563EB?style=for-the-badge" alt="Windows 10 and 11">
<img src="https://img.shields.io/badge/ROUTER_GUIDES-532_models-F59E0B?style=for-the-badge" alt="532 router install guides">
<a href="https://github.com/mehedihasanrabbi4521-source/Openwrt-universal-flasher/releases"><img src="https://img.shields.io/github/downloads/mehedihasanrabbi4521-source/Openwrt-universal-flasher/total?style=for-the-badge&color=7C3AED" alt="Total downloads"></a>
<a href="https://github.com/mehedihasanrabbi4521-source/Openwrt-universal-flasher/stargazers"><img src="https://img.shields.io/github/stars/mehedihasanrabbi4521-source/Openwrt-universal-flasher?style=for-the-badge&color=DB2777" alt="GitHub stars"></a>

<table><tr><td align="center">🔍<br><b>Identify</b></td><td align="center">⬇️<br><b>Download</b></td><td align="center">✅<br><b>Verify</b></td><td align="center">💾<br><b>Back up</b></td><td align="center">⚡<br><b>Flash</b></td><td align="center">🧯<br><b>Recover</b></td></tr></table>

**[📱 OpenWrt Control Center for Android](https://github.com/mehedihasanrabbi4521-source/OPenWrt-)**

**[📚 Router Install Guides (532 models)](guides/README.md)** · [Features](#-features) · [Install](#-how-to-install-on-windows) · [Quick Start](#-quick-start) · [Safety](#%EF%B8%8F-safety-and-limitations) · [FAQ](#-faq) · [বাংলা গাইড](docs/USER_GUIDE_BN.md)

</div>

---

**OpenWrt Universal Flasher** is a Windows app for identifying your router, finding **official OpenWrt firmware**, and managing installation, upgrade, downgrade, backup and recovery. It is built around one rule: **router safety before convenience**.

**Author:** Mehedi Hasan Rabbi · **Version:** 7.9.7 · Independent project, not affiliated with the OpenWrt project.

> ⚠️ **Use with care:** not tested on all routers. Use it at your own risk. A wrong flash can permanently brick a router.

## 📚 Router Install Guides

Step-by-step guides for **532 router models from 62 brands**, each in **English and বাংলা**.

👉 **[Find your router](guides/README.md)** · [Full list on one page](guides/ALL_ROUTERS.md) · [All errors and fixes](guides/troubleshooting-en.md) · [সব ইরোর ও সমাধান](guides/troubleshooting-bn.md)

| Install route (according to the app's data) | Models |
|---|---|
| ✅ LAN cable only | 455 |
| ⚠️ Serial (USB-TTL) is or may be needed | 31 |
| ⚠️ OpenWrt or SSH access needed first | 30 |
| ⛔ No checked method, do not flash | 16 |

In the app, 424 models are **One-button**, 101 are **Guided** and 7 are **Identify only**. None has been tested on real hardware by this project.

<details>
<summary><b>Popular brands</b></summary>

| Brand | Models |
|---|---|
| [TP-Link](guides/brands/tp-link.md) | 100 |
| [D-Link](guides/brands/d-link.md) | 54 |
| [NETGEAR](guides/brands/netgear.md) | 50 |
| [Linksys](guides/brands/linksys.md) | 28 |
| [Xiaomi](guides/brands/xiaomi.md) | 27 |
| [Cudy](guides/brands/cudy.md) | 25 |
| [ASUS](guides/brands/asus.md) | 22 |
| [ELECOM](guides/brands/elecom.md) | 22 |
| [GL.iNet](guides/brands/gl-inet.md) | 20 |
| [I-O DATA](guides/brands/i-o-data.md) | 17 |
| [Buffalo](guides/brands/buffalo.md) | 16 |
| [ipTIME](guides/brands/iptime.md) | 15 |

[All 62 brands →](guides/README.md)
</details>

**বাংলা:** আপনার রাউটারের স্টিকারে মডেল ও ভার্সন দেখুন, তারপর [গাইড তালিকা](guides/README.md) থেকে ব্র্যান্ড খুলে **বাংলা** লিংকে চাপুন।

## 🔄 How It Works

<img src="assets/workflow.svg" width="100%" alt="Detect, verify, back up, flash and health check">

## ✨ Features

| Feature | What you get |
|---|---|
| **🔍 Router identification** | Detects your router without guessing the model from MAC or gateway IP |
| **📦 Official firmware** | HTTPS downloads from official OpenWrt hosts, with SHA-256 and size checks |
| **⚙️ Install and upgrade** | Upgrade or downgrade with preflight and health checks |
| **💾 Backup and restore** | AES-256-GCM encrypted configuration backups |
| **🛟 Recovery** | Guidance matched to the type of failure |
| **🌐 Network tools** | Topology, traceroute, HTTP test, subnet calculator, diagnostic report |
| **🔐 SSH tools** | Saved routers, key generation, host key approval, single-command terminal |
| **🌍 Languages** | English and Bengali, plus partial machine translations |

## 💻 Requirements

- Windows 10 (version 1809 or later) or Windows 11, 64-bit
- Ethernet cable for flashing
- Windows **OpenSSH Client** for SSH features
- Internet connection for the first device database sync

## 📥 How to Install on Windows

1. Open the [release page](https://github.com/mehedihasanrabbi4521-source/Openwrt-universal-flasher/releases/latest) and expand **Assets**.
2. Download `OpenWrt-Universal-Flasher-7.9.7-Setup.exe`.
3. Optionally verify it against `SHA256SUMS.txt`: `Get-FileHash <file> -Algorithm SHA256`
4. Run the installer and allow administrator permission.
5. Unsigned builds may trigger SmartScreen. After checking the source, choose **More info → Run anyway**.

**Portable:** extract `OpenWrt-Universal-Flasher-7.9.7-Portable.zip` and run `OpenWrtUniversalFlasher.exe`.

## 🚀 Quick Start

1. Connect your PC to the router with an Ethernet cable.
2. Let the app sync the device database.
3. Detect the router and confirm the exact model and hardware revision on its label.
4. Back up your settings where possible.
5. Follow the steps shown. Keep power and cable connected while flashing.

Need model-specific help? Open [your router's guide](guides/README.md).

## 🛡️ Safety and Limitations

- Flashing is blocked if a critical preflight check fails.
- No hardware-verified device profiles ship yet. The app automates many install steps, but no model's procedure is confirmed on a real router.
- Automatic sysupgrade needs an Ethernet connection, SSH key login and passing checks.
- Real router flashing has **not been hardware-tested**. See the [hardware test checklist](docs/hardware-test-checklist.md) and [known limitations](docs/known-limitations.md).

## 🧯 Common Problems

| Problem | Fix |
|---|---|
| Router page does not open | Use a LAN port, turn Wi-Fi and VPN off, set the PC IP to automatic |
| Stock page rejects the file | Stop. Check model and hardware revision; never force another file |
| Router never asks for the TFTP file | Check PC IP and file name, allow the app in the firewall, repeat the Reset timing |
| Checksum mismatch | Delete the file and download again |
| Router does not come back | Wait 10 minutes, then follow the Recovery section of your router's guide |

Full list: [English](guides/troubleshooting-en.md) · [বাংলা](guides/troubleshooting-bn.md)

## ❓ FAQ

**Is my router supported?**
Search the [router list](guides/ALL_ROUTERS.md) and match the hardware revision.

**Can it flash any router?**
No. The router must be supported by OpenWrt, and support in this app varies by model and revision.

**Where does the firmware come from?**
From official OpenWrt download servers.

**Does it work on Android?**
This is a Windows app. To manage an OpenWrt router from Android, use OpenWrt Control Center.

## 📱 Companion App: OpenWrt Control Center (Android)

[![OpenWrt Control Center Android app for OpenWrt router management](https://raw.githubusercontent.com/mehedihasanrabbi4521-source/OPenWrt-/HEAD/assets/social-preview.png)](https://github.com/mehedihasanrabbi4521-source/OPenWrt-)

After installing OpenWrt, manage your router from your phone with **[OpenWrt Control Center](https://github.com/mehedihasanrabbi4521-source/OPenWrt-)**: Wi-Fi, connected devices, speed test, VPN, firewall and hotspot vouchers.

```mermaid
flowchart LR
    A["💻 Universal Flasher<br>Install OpenWrt"] --> B["📡 OpenWrt router"] --> C["📱 Control Center<br>Manage from Android"]
    style A fill:#2563eb,color:#fff
    style B fill:#059669,color:#fff
    style C fill:#7c3aed,color:#fff
```

- ⬇️ [Download the latest Android app](https://github.com/mehedihasanrabbi4521-source/OPenWrt-/releases/latest)
- 🌐 [Official website](https://mehedihasanrabbi4521-source.github.io/OPenWrt-/)
- 💻 [Source code](https://github.com/mehedihasanrabbi4521-source/OPenWrt-)

## 🔧 Build from Source

```
pip install -r requirements-dev.txt
python scripts/check_all.py
python -m unittest discover -s tests -t . -v
python -m app.main
```

Windows builds are produced by the GitHub Actions workflow. See the [developer guide](docs/developer-guide.md) and [release guide](docs/release-guide.md).

## 🤝 Feedback

Report bugs in GitHub Issues with your router model, hardware revision and app version. See [LICENSE](LICENSE) for terms.

---

<div align="center">

**Developed by Mehedi Hasan Rabbi**

If this project helps you, please give it a ⭐

</div>

*Keywords: OpenWrt flasher, OpenWrt installer for Windows, router firmware tool, sysupgrade, OpenWrt backup and recovery, install OpenWrt on router*
