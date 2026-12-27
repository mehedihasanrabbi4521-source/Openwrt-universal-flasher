# Requirement matrix 5.1.0
"TESTED" means automated tests passed on Linux with simulated/mocked adapters, sockets, routers, drivers, and Qt-stub UI — NOT on real Windows 10/11 or router hardware.

| Master Prompt § | Requirement | Status |
|---|---|---|
| P1 | Static IP Apply/Restore GUI with user confirmation, snapshot persistence, public DNS restore fix, PowerShell quote-escaping fix, automatic rollback, and UAC cancellation handling | TESTED |
| P2 | Driver Install, Update, Backup, Restore GUI + offline INF repository scan, bare drive-root guard, preflight validation, manifest loading, and detailed pnputil summary | TESTED |
| P3 | Read-only Windows Firewall, administrator privilege, OS build, tool, and adapter diagnostics (`win_diag.py`) wired into NetTools and core self-diagnostics | TESTED |
| P4 | Windows 10/11 compatibility audit & fixes (`restore_script` quoting & public DNS, `driver_script` root guard, `installer.iss` `MinVersion=10.0.17763`, `test_v502_extras` Windows path leak fix) | TESTED |
| P5 | Dashboard live status tiles enriched with active static-IP snapshot state, offline driver readiness, recovery signals, and admin/firewall diagnostics | TESTED |
| P6 | Complete Bengali (`bn`) and English (`en`) translations for all 27 new v5.1.0 UI/diagnostic keys (100% coverage) | TESTED |
| P7 | Investigated all 19 skipped tests (18 PySide6 CI tests + 1 Windows DPAPI test) and fixed ResourceWarnings (`test_v504_probes.py`, `test_v37_detection.py`) | TESTED |
| P8 | Qt-stub UI wiring tests and expanded v5.1.0 test suite (`tests/test_v510.py`) | TESTED |
| P9 | Existing discovery protocols, router identification, and recovery detection verified via full regression suite | TESTED |
| P10 | Documentation, version synchronization (`5.1.0`), requirement matrix, and GitHub Actions workflows (`build-windows.yml` hardened with `workflow_dispatch`, exit-code checks, signtool guard, UTF-8 no-BOM checksums) | TESTED |

## External validation
| Item | Status |
|---|---|
| Windows 10/11 execution (PowerShell, netsh, pnputil, Windows Firewall cmdlets, UAC, DPAPI, SendARP, WinError codes) | NOT TESTED (requires Windows 10/11 runner or hardware) |
| Windows EXE / One-file EXE / Inno Setup installer build | NOT BUILT LOCALLY (configured via `.github/workflows/build-windows.yml` and `release.yml`) |
| Real PySide6 visual UI rendering (18 skipped tests on headless Linux without PySide6) | NOT TESTED (runs in GitHub Actions `qt-linux` and `windows-latest` jobs) |
| `pip-audit` vulnerability scan | NOT RUN (`pip-audit` not installed in this Linux VM; configured in GitHub Actions) |
| Real routers (TP-Link, MikroTik, ASUS, D-Link, GL.iNet, Xiaomi, OpenWrt, etc.) | NOT TESTED (requires hardware) |
