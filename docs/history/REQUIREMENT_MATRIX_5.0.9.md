# Requirement matrix 5.0.9
"TESTED" means automated tests passed on Linux with simulated/mocked adapters, sockets, routers, and drivers — NOT on real Windows 10/11 or router hardware.

| Master Prompt § | Requirement | Status |
|---|---|---|
| P1 | LAN detection: per-adapter TCP probing, duplicate-IP separation, IPv6 neighbor discovery (link-local + ULA, Linux + Windows parsers), unsupported adapter reporting, visible ICMP/mDNS/SSDP/MNDP errors | TESTED |
| P2 | Safe DHCP-less router detection and guided static-IP configuration with snapshot persistence, explicit user confirmation gate, and automatic rollback | TESTED |
| P3 | Ethernet driver hardware-ID matching, DriverVer version/catalog metadata, offline package completeness check, version comparison, and pnputil backup/install/update/restore script generation + manifest | TESTED |
| P4 | TCP/UDP, HTTP/HTTPS, SSH, Telnet, TFTP, mDNS, SSDP discovery audit and error reporting fixes | TESTED |
| P5 | Router identification using OUI safe/brand hint, multi-source evidence (ubus, MNDP, SSDP, HTTP/realm/server, SSH banner), firmware classification, and GL.iNet public endpoint | TESTED |
| P6 | U-Boot, BOOTP (options 60/66/67 + siaddr/ciaddr), TFTP RRQ detail/hints, and vendor-specific recovery detection (web UI, TFTP filenames, bootlog) | TESTED |
| P7 | Dashboard status tiles (adapters, drivers, recovery, live diagnostics) wired to real observed state with en/bn translations | TESTED |

## External validation
| Item | Status |
|---|---|
| Windows 10/11 execution (PowerShell, netsh, pnputil, SendARP, WinError socket codes, Firewall behavior) | NOT TESTED (requires Windows 10/11) |
| Windows EXE / Inno Setup installer build | NOT BUILT (requires Windows / PyInstaller + Inno Setup) |
| Real routers (TP-Link, MikroTik, ASUS, D-Link, GL.iNet, Xiaomi, OpenWrt, etc.) | NOT TESTED (requires hardware) |
| Live IEEE OUI registry & OpenWrt server downloads | NOT TESTED |
| Real Qt visual rendering of updated Dashboard tiles | NOT TESTED (headless Linux; Qt-stub tests only) |
