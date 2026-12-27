# Installation

## Windows (end users)
1. Download `OpenWrt-Universal-Flasher-<version>-Setup.exe` (installer), `OpenWrt-Universal-Flasher-<version>-Portable.zip` (unzip and run) or the single file `OpenWrt-Universal-Flasher-<version>.exe` from the GitHub release. Verify the file against `SHA256SUMS.txt`.
2. Run the installer, or unzip the portable build anywhere writable and start `OpenWrtUniversalFlasher.exe`.
3. Settings, backups and the device database live in `%APPDATA%\OpenWrtUniversalFlasher` (installer and portable builds share it).
4. Builds are **unsigned** unless the maintainer configured a certificate (see `signing-and-release-setup.md`). Windows SmartScreen will warn for unsigned builds. In-app updates refuse to install unsigned installers.

Requirements: Windows 10/11 64-bit, an Ethernet cable to the router for any flashing operation, and the Windows OpenSSH client (`ssh`/`scp`, an optional Windows feature) for SSH-based features.

## From source (developers)
```
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements-dev.txt
python scripts/check_all.py && python scripts/static_check.py && python scripts/scope_check.py
python -m unittest discover -s tests -t . -v
python -m app.main
```
Real-Qt tests (`tests/test_ui.py`, `tests/test_ui_lifecycle.py`) run when PySide6 is installed; set `QT_QPA_PLATFORM=offscreen` on a headless machine.

## First start
The application downloads the device database from official OpenWrt servers automatically (Settings → Database synchronisation). It works offline afterwards using the last good copy. If the first download fails (no network), the Firmware Center and device selector are empty until a synchronisation succeeds.

## Requirements for SSH-based features (3.6.0)
Backup, restore, upgrade/install automation, SSH key generation and the Terminal use the **OpenSSH client** that ships with Windows 10/11 (`ssh.exe`, `scp.exe`, `ssh-keygen.exe`, `ssh-keyscan.exe`). If *Settings > Apps > Optional features > OpenSSH Client* is missing, install it first. Without it those features report an error instead of working; discovery, the database, the Firmware Center, Network Tools and the diagnostic report do not need it. The application never asks for or stores SSH passwords: use SSH keys (Saved Routers > *Generate SSH key…*), and approve each router's host key by fingerprint before first use (Terminal > *Verify host key*).

## Verifying a download
Compare the SHA-256 of the installer or portable zip with `SHA256SUMS.txt` published with the release (`Get-FileHash <file> -Algorithm SHA256`). Builds are unsigned unless the release notes say otherwise.
