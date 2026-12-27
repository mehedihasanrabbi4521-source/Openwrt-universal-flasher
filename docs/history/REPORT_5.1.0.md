# OpenWrt Universal Flasher v5.1.0 FINAL — Report

**Environment:** Linux (Python 3.12.16). No Windows 10/11 OS, no PySide6 installed in this VM, no `pip-audit` installed in this VM, no real routers, and no local EXE/Inno Setup build (Windows packaging is configured via GitHub Actions).

## Completed in v5.1.0 FINAL (Priority Tasks 1–10)

1. **Static IP Apply/Restore GUI & Rollback** ([`static_ip.py`](app/detection/static_ip.py), [`pages_main.py`](app/ui/pages_main.py))
   - Added guided Static IP Helper expander in `Detection` with `[no-DHCP]` adapter tagging, private IPv4 presets, editable IP/prefix/gateway, explicit destructive confirmation dialog, disk snapshot persistence (`static_ip_snapshot.json`), **Apply Static IP**, **Restore Previous IP**, and UAC cancellation (`1223`) handling.
   - Added `apply_with_rollback()` (automatic rollback on apply or post-apply verification failure; removes untouched snapshot on UAC cancel `1223`) and `describe_snapshot()`.
   - Fixed two real Windows 10/11 bugs in `restore_script()`: (a) `_validate_dns_ipv4()` now accepts public IPv4 DNS servers (e.g. `8.8.8.8`, `1.1.1.1`) instead of rejecting them, and (b) embedded double quotes inside PowerShell `-ArgumentList '-NoProfile -Command "..."'` are escaped as `\"`.

2. **Driver Install, Update, Backup, Restore GUI & Offline Support** ([`extras.py`](app/detection/extras.py), [`pages_main.py`](app/ui/pages_main.py))
   - Added **Update Drivers**, **Restore Drivers**, and **Scan Offline Drivers** buttons alongside **Backup** and **Install** in `Detection`.
   - Added preflight folder/`.inf` validation before UAC elevation, bare drive-root guard (`C:\`/`D:\`), `load_backup_manifest()`, and `run_driver_detailed()` returning `exit_code`, `summary`, `manifest_path`, and `stderr`.
   - Offline repository scanning reports total `.inf` packages, `offline_ready` count, missing catalog files, and ranked hardware-ID matches against detected adapters.

3. **Windows Firewall, Admin Privilege & Adapter Diagnostics** ([`win_diag.py`](app/networking/win_diag.py), [`diagnostics.py`](app/core/diagnostics.py), [`pages_v2.py`](app/ui/pages_v2.py))
   - Added read-only `app/networking/win_diag.py`: `is_admin()`, `windows_version_info()`, `parse_firewall_profiles()`, `parse_firewall_udp_rules()`, `firewall_status()`, `adapter_diagnostics()`, `run_platform_diagnostics()`, and `format_diagnostics()`.
   - Wired **Win/Firewall Diag** button into `NetTools` (`pages_v2.py`) publishing `ctx.last_win_diag` to Dashboard.
   - Added `tool.netsh`, `tool.pnputil`, `admin`, and `firewall` checks to `app/core/diagnostics.py` (strictly read-only; honest unsupported note on non-Windows).

4. **Windows 10/11 Compatibility Audit & Fixes**
   - Fixed `static_ip.restore_script()` quote escaping and public DNS restore validation.
   - Added bare drive-root check in `extras.driver_script()`.
   - Set `MinVersion=10.0.17763` (Windows 10 1809+ / Windows 11) in [`installer.iss`](installer.iss).
   - Fixed `tests/test_v502_extras.py` writing a literal `D:\b` directory on Linux (removed stray `D:\b` directory from package).

5. **Dashboard Live Status** ([`pages_v2.py`](app/ui/pages_v2.py))
   - Enriched `adapters` tile (warns if `static_ip_snapshot.json` is active), `drivers` tile (shows offline INF readiness), `recovery` tile, and `diagnostics` tile (shows `admin`/`standard` + `fw-block`/`fw-off`/`fw-ok`/`fw-n/a`, checking `blocking_inbound` before `fw-off`).

6. **Bengali & English Translations** (`resources/translations/en.json`, `resources/translations/bn.json`)
   - Added 27 new keys (`sip.*`, `uni.*`, `diag.admin`, `diag.firewall`, `net.win_diag`, `dash.static_active`, `dash.restore_hint`).
   - 100% coverage in both `en` and `bn`; regenerated `docs/localization-status.md`.

7. **Skipped Tests Investigation & ResourceWarnings**
   - All 19 skipped tests identified:
     - **18 tests** skipped because `PySide6` is not installed in this Linux VM (`test_ui.py`, `test_ui_lifecycle.py`, `test_ui_v36_real.py`) — run in GitHub Actions `qt-linux` and `windows-latest`.
     - **1 test** skipped because Windows DPAPI runs on Windows only (`test_real_dpapi_roundtrip` in `test_v3_connection.py`).
   - Fixed `tests/test_v504_probes.py` unclosed file `ResourceWarning` and improved `tests/test_v37_detection.py` HTTP server cleanup (`Connection: close` + thread join before `server_close`).
   - One pre-existing non-fatal GC `ResourceWarning` remains in `socketserver.py:706` (`unclosed <socket.socket [closed] fd=5>` from an existing loopback HTTP test server; does not fail `-W error::ResourceWarning`).

8. **Test Coverage & UI Wiring Tests** ([`tests/test_v510.py`](tests/test_v510.py), [`tests/test_core.py`](tests/test_core.py))
   - Added 10 new focused tests in `tests/test_v510.py` (552 total tests, 0 failures).
   - Updated `tests/test_core.py` expected version assertion to `5.1.0`.

9. **Protocol, Router Identification & Recovery Detection Verification**
   - Verified via the full 552-test regression suite (all existing v3.6–v5.0.9 tests pass).

10. **Documentation, Version Sync & GitHub Actions Workflows**
    - Synchronized version to `5.1.0` across `version.json`, `pyproject.toml`, `installer.iss`, `README.md`, `CHANGELOG.md`, `REPORT.md`, `REPORT_5.1.0.md`, `REQUIREMENT_MATRIX_5.1.0.md`, `PROJECT_PROGRESS.md`, `REMAINING_TASKS.md`, and `SESSION_HANDOVER.md`.
    - Hardened [`.github/workflows/build-windows.yml`](.github/workflows/build-windows.yml): added `workflow_dispatch: {}`, `$ErrorActionPreference = 'Stop'`, `$LASTEXITCODE` checks on PyInstaller/ISCC/manifest generation, `signtool.exe` existence guard, single `*-Setup.exe` selection, and `-Encoding utf8NoBOM` for `SHA256SUMS.txt`.
    - Preserved `.github/workflows/tests.yml` (`windows-latest` + `qt-linux`) and `.github/workflows/release.yml`.

## Verification Summary

| Check | Result |
|---|---|
| `python3 scripts/check_all.py` | **PASS** (`OK version=5.1.0 languages=65 themes=6`) |
| `python3 scripts/static_check.py` | **PASS** (`static check OK`) |
| `python3 scripts/audit_scan.py` | **PASS** (`scanned 144 modules; findings not covered by a written allowance: 0`) |
| `python3 scripts/scope_check.py` | **PASS** (`scope check OK`) |
| `ruff check .` | **PASS** (`All checks passed!`) |
| `pip-audit -r requirements.txt` | **NOT RUN** (`pip-audit` not installed in this Linux VM; enabled in GitHub Actions) |
| `python3 -W error::ResourceWarning -m unittest discover -s tests -t .` | **PASS** (`Ran 552 tests in 33.893s — OK (skipped=19)`, full log in `TEST_LOG_5.1.0.txt`) |

## Tested vs Untested vs Unsupported

### Tested (automated on Linux, simulated/mocked)
- Static IP validation, public DNS restore fix, PowerShell quote escaping, confirmation gate, snapshot roundtrip, and `apply_with_rollback()` paths
- Driver `backup`/`install`/`update`/`restore` validation, bare drive-root guard, manifest write/load, `pnputil` summary parsing, and offline INF matching
- Windows Firewall profile/UDP-rule JSON parsing (simulated), admin check, adapter diagnostics, formatting, and core self-diagnostics
- Dashboard live tiles (static IP snapshot warning, offline driver readiness, recovery signals, admin/firewall status) and NetTools `win_diagnostics` wiring via Qt-stub
- `en`/`bn` 100% translation coverage (including all 27 new keys) and GitHub Actions workflow sanity checks
- Full 552-test regression suite (0 failures, 19 skipped)

### Untested (requires Windows 10/11, GitHub Actions, or real hardware)
- Actual Windows 10/11 execution of PowerShell, `netsh`, `pnputil`, `Get-NetFirewallProfile`/`Get-NetFirewallRule`, UAC prompts, DPAPI, `SendARP`, and WinError codes
- Real PySide6 visual rendering (18 skipped tests on headless Linux; runs in GitHub Actions `qt-linux` and `windows-latest`)
- Windows `.exe`, one-file `.exe`, Portable ZIP, and Inno Setup installer build (must be run via GitHub Actions)
- `pip-audit` vulnerability scan (must be run in environment with `pip-audit` / GitHub Actions)
- Real routers (TP-Link, MikroTik, ASUS, D-Link, GL.iNet, Xiaomi, OpenWrt, etc.)

### Unsupported / Honest Limits
- Firewall diagnostics are **read-only** (never modify Windows Firewall rules automatically).
- BOOTP/DHCP/TFTP discovery listeners remain **listen-only** during discovery.
- Non-English translations beyond `bn` are not updated for the 27 new v5.1.0 keys (they fall back cleanly to English as per catalog policy).
- Hardware-verified flashing profiles: none bundled (unchanged safety policy).
