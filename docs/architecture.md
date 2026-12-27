# Architecture
Python 3.12 + PySide6, PyInstaller (one-folder) + Inno Setup installer. Core logic uses only the standard library so it is unit-testable without Qt and without hardware.

| Package | Role |
|---|---|
| `app/core` | version (single source `version.json`), branding (fixed author), settings (validated, atomic), logging (redacting) |
| `app/security` | secret redaction, path/filename validation, allow-listed no-shell subprocess runner |
| `app/firmware` | official `profiles.json` parser, image typing, SHA-256 verify, trusted resumable download, recommendation |
| `app/database` | profile schema validation, versioned store with rollback, unverified-profile builder, SQLite history |
| `app/detection` | PowerShell-JSON network discovery (locale independent), gateway candidates, evidence-based identification |
| `app/flashing` | install-method decision, preflight safety engine, SSH sysupgrade executor (key auth only) |
| `app/backup` | manifest creation/validation, restore compatibility |
| `app/updates` | update manifest + Authenticode trust evaluation |
| `app/flashing/orchestrator.py`, `post_install.py` | session state machine binding wizard to the safety engine; observed reboot/reconnect/verify states |
| `app/recovery` | read-only single-file TFTP server (blksize), bound to the profile's server IP |
| `app/updates/apply.py` | download, verify, snapshot, launch, reconcile at start-up, snapshot rollback |
| `app/localization`, `app/themes`, `app/ui` | catalog, tokens/QSS with WCAG checks, PySide6 shell |

Key decisions: profiles generated from official metadata are never trusted for installation; `automated` requires `verified` + `hardware_tested` + official docs (enforced by the schema); safety checks have no bypass; network discovery uses `Get-Net*` JSON because `ipconfig`/`arp` output is localized.


## Wizard to 14 steps
The 14 specified steps are grouped into 7 screens (connect+detect, confirm, compatibility, firmware, backup, safety+method, install+monitor+reboot+verify+result). The step bar names the covered steps.

## Automation policy
Only `sysupgrade-ssh` is an automated executor, and only for profiles that are `verified` with `hardware_tested: true`. No such profile ships; every installation is therefore guided until a maintainer curates and hardware-tests a profile. Guided mode still enforces image/checksum/board checks and then verifies the result by observing the router.


## 3.6.0 additions

| Module | Role |
|---|---|
| `app/core/operations.py` | Operation Center: thread-safe task registry, persisted history, per-router conflict prevention, cancellation only for cancellable tasks. `run_async(track=...)` registers worker tasks. |
| `app/core/safeio.py` | Tolerant JSON/SQLite loading; damaged files are set aside, never overwritten. |
| `app/core/provenance.py` | Labels facts as live / stale / cached / local / unavailable (Dashboard). |
| `app/core/export.py` | Redacted diagnostic report; the saved file must equal the previewed text. |
| `app/monitoring/health.py` | Router health parsers, SSH/ubus access with fixed commands, stoppable monitor. |
| `app/terminal/{classify,hostkeys,session}.py` | Command classification, app-owned strict host-key trust, one-shot SSH execution. |
| `app/firmware/{library,matching}.py` | Local firmware library and evidence-based matching against official metadata or earlier verified downloads. |
| `app/networking/{topology,diagnostics}.py` | Topology model (discovered vs manual), traceroute, HTTP/TLS test, subnet calculator. |
| `app/ui/pages_tools36.py` | Terminal and Topology pages; Health, Library and Export widgets. `pages_operations.py`: Operation Center page. |
