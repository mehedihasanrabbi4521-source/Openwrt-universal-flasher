# OpenWrt Universal Flasher v5.0.9 FINAL — Report

**Environment:** Linux (Python 3.12.16). No Windows 10/11 OS, no real routers, no physical Ethernet/Wi-Fi adapter testing, and no PyInstaller/Inno Setup Windows `.exe`/installer build were available in this environment.

## Completed (Priority Tasks 1–7)

1. **LAN Detection** ([network.py](app/detection/network.py), [discovery.py](app/detection/discovery.py), [lan.py](app/detection/lan.py), [lanhelp.py](app/detection/lanhelp.py), [universal.py](app/detection/universal.py))
   - Per-adapter TCP probing (`source_ip` binding in `_tcp_open` and `lan.scan`, plus `sweep(..., bind_source=True)`).
   - Duplicate-IP separation: `lan.scan` keys devices by `(adapter_index, ip)` when adapters are provided, preserving separate routers sharing `192.168.1.1` across different adapters.
   - IPv6 discovery: adapter IPv6 address/gateway/DNS fields, link-local + ULA (`fc00::/7`) neighbor parsing for both Windows (`netsh`) and Linux (`ip -6 neigh`), and `universal.ipv6_scan_linux()`.
   - Unsupported adapter classification (`classify_adapter` & `lanhelp.unsupported_notes`) flagging Bluetooth, WWAN/cellular, virtual, VPN, loopback, tunnel, and unknown media types.
   - Visible errors for ICMP, mDNS, SSDP, MNDP, and TFTP socket/permission/port failures via `lanhelp.explain`.

2. **Safe DHCP-less Router Detection & Guided Static-IP** ([static_ip.py](app/detection/static_ip.py))
   - Detects connected Ethernet adapters with no address or APIPA (`169.254.x.x`).
   - Provides private IPv4 presets (`192.168.1.2/24`, `192.168.0.2/24`, `192.168.8.2/24`, `192.168.88.2/24`, `192.168.31.2/24`, `192.168.50.2/24`, `192.168.10.2/24`, `192.168.0.66/24`).
   - Requires explicit `confirmed=True` and strict private IPv4 validation before generating/running any change.
   - Persists `AdapterConfigSnapshot` (DHCP vs static IPv4, prefix, gateways, DNS) to disk prior to applying; `temporary_static_ip` automatically restores exact previous settings in a `finally` block.

3. **Ethernet Driver Hardware-ID Matching & Offline Support** ([driver_repo.py](app/detection/driver_repo.py), [extras.py](app/detection/extras.py))
   - Full INF metadata parsing (`DriverVer`, `Provider`, `CatalogFile`, catalog file presence / `offline_ready` check).
   - Ranked `DriverMatch` objects (`exact_subsys_rev`, `subsys`, `rev`, `usb_mi_rev`, `usb_mi`, `usb_rev`, `generic`) and `compare_driver_version()`.
   - `pnputil` elevated script generation for `backup`, `install`, `update`, and `restore` with folder/.inf preflight validation, unsafe character rejection, backup manifest JSON, and `parse_pnputil_output()`.

4. **Protocol Discovery Audit & Fixes** ([probes.py](app/detection/probes.py), [lan.py](app/detection/lan.py), [universal.py](app/detection/universal.py))
   - Fixed duplicate `import time` in `universal.py`.
   - Centralized HTTPS fingerprinting in `probes.web_info` using `webdetect.http` (no proxy, same-host redirects, zero new `audit_scan.py` allowances).
   - Added SSH banner parsing (`ssh_banner_info`), expanded firmware markers (ImmortalWrt, FriendlyWrt, Gargoyle, FreshTomato, Tomato, Padavan, Asuswrt-Merlin, AirOS, EdgeOS, UniFi, KeeneticOS, GL.iNet, Breed, U-Boot), and visible UDP/TFTP/mDNS/SSDP/MNDP/ICMP error collection.
   - Fixed mDNS socket option ordering (`bind` before `IP_MULTICAST_IF`) and IPv6 ULA check (`fc00::/7` instead of Python's `is_private` which includes `2001:db8::/32`).

5. **Router Identification** ([oui.py](app/detection/oui.py), [identify.py](app/detection/identify.py), [webdetect.py](app/detection/webdetect.py))
   - Added `OuiDatabase.lookup_safe()` and `OuiDatabase.brand_hint()` (weak evidence only; no unreviewed hardcoded OUI table).
   - Extended `identify()` with optional `ssdp_info`, `mndp_info`, `ssh_banner`, `server_header`, `http_realm`, and `firmware_hint`.
   - Added GL.iNet `/cgi-bin/api/router/hello` endpoint and OpenWrt/ImmortalWrt/LEDE/LuCI detection in `webdetect.fingerprint`.

6. **U-Boot, BOOTP, TFTP & Vendor-Specific Recovery Detection** ([recovery_detect.py](app/detection/recovery_detect.py), [bootp.py](app/detection/bootp.py), [tftp_listen.py](app/detection/tftp_listen.py), [netinfo.py](app/detection/netinfo.py))
   - Parses BOOTP/DHCP options 60 (vendor class), 66 (TFTP server), 67 (bootfile), plus `siaddr`/`ciaddr`, attaching bootloader hints.
   - Parses TFTP RRQ mode and options (e.g., `blksize`) and attaches vendor filename hints (TP-Link, Xiaomi/Redmi, OpenWrt, D-Link, MikroTik/RouterBOOT, MediaTek/ARM, generic U-Boot).
   - Detects bootloader recovery web UI signatures (Breed, pb-boot, U-Boot HTTP, ASUS/Broadcom CFE MiniWeb, D-Link Emergency Room, GL.iNet U-Boot, OpenWrt failsafe).
   - Unified `collect_findings()` combining BOOTP, TFTP RRQ, active TFTP server, HTTP recovery signatures, and serial boot logs.

7. **Dashboard & Live Diagnostics** ([pages_v2.py](app/ui/pages_v2.py), [pages_main.py](app/ui/pages_main.py), `resources/translations/en.json`, `resources/translations/bn.json`)
   - Added `adapters`, `drivers`, `recovery`, and `diagnostics` tiles fed strictly from observed state.
   - Wired `lan_scan`, `universal_scan`, `listen_boot`, and `check_drivers` to display visible errors/unsupported adapters and publish observed summaries to `ctx`.
   - Updated `en.json` and `bn.json` (100% coverage) and regenerated `docs/localization-status.md`.

## Verification Summary

| Check | Result |
|---|---|
| `python3 scripts/check_all.py` | **PASS** (`OK version=5.0.9 languages=65 themes=6`) |
| `python3 scripts/audit_scan.py` | **PASS** (`scanned 143 modules; findings not covered by a written allowance: 0`) |
| `ruff check .` | **PASS** (`All checks passed!`) |
| `pip-audit` | **NOT RUN** (`pip-audit` not installed in this environment) |
| `python3 -m unittest discover -s tests -t .` | **PASS** (`Ran 542 tests in 32.806s — OK (skipped=19)`, full log in `TEST_LOG_5.0.9.txt`) |

### Pre-existing ResourceWarnings (unchanged, non-fatal)
- `threading.py`: unclosed loopback socket warning from an existing test.
- `tests/test_v504_probes.py:24`: unclosed file handle in `p.open(...)`.

## Tested vs Untested vs Unsupported

### Tested (automated on Linux, simulated/mocked)
- Per-adapter TCP `source_ip` probing and duplicate-IP separation
- Adapter classification (Ethernet, Wi-Fi, Bluetooth, VirtualBox/virtual/VPN/tunnel)
- IPv6 neighbor parsing (Windows `netsh` format and Linux `ip -6 neigh` format, link-local + ULA `fc00::/7`)
- Visible error reporting for SSDP, MNDP, mDNS, ICMP, DHCP bind failures
- DHCP-less detection, static-IP validation, confirmation gate, snapshot roundtrip, and automatic rollback via mocked runner
- Offline INF parsing, catalog completeness, ranked hardware-ID matching, version comparison, `pnputil` script generation, manifest export, and output parsing
- Firmware classification, SSH banner parsing, OUI safe/brand_hint, multi-source `identify()`, GL.iNet webdetect endpoint
- BOOTP options 60/66/67 + `siaddr`/`ciaddr`, TFTP RRQ options, vendor filename & web recovery signatures, unified `collect_findings`
- Full existing 530-test regression suite + 12 new focused v5.0.9 tests (542 total, 0 failures)

### Untested (requires Windows 10/11 or real hardware)
- Actual Windows execution of PowerShell, `netsh` static-IP apply/restore, `pnputil` backup/install/update/restore, `SendARP`, WinError codes, and Firewall behavior
- Real routers (TP-Link, MikroTik, ASUS, D-Link, GL.iNet, Xiaomi, OpenWrt, etc.)
- Real Qt GUI rendering of the updated Dashboard tiles (headless Linux; Qt-stub tests only)
- Live IEEE OUI registry and OpenWrt server downloads
- Windows `.exe` / Inno Setup installer (not built; requires Windows or CI workflow)

### Unsupported / Remaining Honest Limits
- BOOTP/DHCP/TFTP listeners are **listen-only** (no DHCP lease or TFTP firmware is served automatically during discovery; TFTP recovery server remains strictly gated on verified device profile + verified image).
- Firewall rules are not read or automatically modified.
- UI button wiring for direct one-click guided static-IP apply/restore dialogs and driver `update`/`restore` buttons (backend modules are complete and tested; existing UI buttons for `backup`/`install` remain intact).
- New Dashboard/error strings are English only (except the 6 new Dashboard translation keys which have both `en` and `bn`).
- Hardware-verified flashing profiles: none bundled (unchanged safety policy).
