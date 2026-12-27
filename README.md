<div align="center">

<img src="assets/banner.svg" width="100%" alt="OpenWrt Universal Flasher: OpenWrt firmware installer for Windows">

# OpenWrt Universal Flasher

### OpenWrt Firmware Installer and Router Toolkit for Windows

*Identify. Verify. Flash with care.*

<a href="https://github.com/mehedihasanrabbi4521-source/Openwrt-universal-flasher/releases/tag/v7.9.7"><img src="https://img.shields.io/badge/DOWNLOAD-v7.9.7-16A34A?style=for-the-badge" alt="Download v7.9.7"></a>
<img src="https://img.shields.io/badge/PLATFORM-Windows_10_%7C_11-2563EB?style=for-the-badge" alt="Windows 10 and 11">
<img src="https://img.shields.io/badge/STATUS-Pre--release-F59E0B?style=for-the-badge" alt="Pre-release">

[Features](#-features) · [Install](#-how-to-install-on-windows) · [Quick Start](#-quick-start) · [Safety](#%EF%B8%8F-safety-and-limitations) · [FAQ](#-faq) · [বাংলা গাইড](docs/USER_GUIDE_BN.md)

</div>

---

**OpenWrt Universal Flasher** is a Windows app for identifying your router, finding **official OpenWrt firmware**, and managing installation, upgrade, downgrade, backup and recovery. It is built around one rule: **router safety before convenience**.

**Author:** Mehedi Hasan Rabbi · **Version:** 7.9.7 · Independent project, not affiliated with the OpenWrt project.

> ⚠️ **Pre-release:** not tested on all routers. Use it at your own risk. A wrong flash can permanently brick a router.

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

1. Open the [release page](https://github.com/mehedihasanrabbi4521-source/Openwrt-universal-flasher/releases/tag/v7.9.7) and expand **Assets**.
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

## 🛡️ Safety and Limitations

- Flashing is blocked if a critical preflight check fails.
- No verified device profiles ship yet. Installing from stock firmware is **guided**, not automatic.
- Automatic sysupgrade needs an Ethernet connection, SSH key login and passing checks.
- Real router flashing has **not been hardware-tested**. See the [hardware test checklist](docs/hardware-test-checklist.md) and [known limitations](docs/known-limitations.md).

## ❓ FAQ

**Can it flash any router?**
No. The router must be supported by OpenWrt, and support in this app varies by model and revision.

**Where does the firmware come from?**
From official OpenWrt download servers.

**Does it work on Android?**
This is a Windows app. To manage an OpenWrt router from Android, use OpenWrt Control Center.

## 📱 Companion App: OpenWrt Control Center (Android)

Manage Wi-Fi, devices, hotspot, VPN and speed tests after OpenWrt is installed.

- [Download the Android app (v6.5.3)](https://github.com/mehedihasanrabbi4521-source/OPenWrt-/releases/tag/v6.5.3)
- [Official website](https://mehedihasanrabbi4521-source.github.io/OPenWrt-/)
- [Source code](https://github.com/mehedihasanrabbi4521-source/OPenWrt-)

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
