# 7.0.9 report: stock SSH database

## Changes
- New: app/database/stock_ssh.py (load, match, profile, search, validation), app/ui/stock_ssh_panel.py,
  resources/stock_ssh_db.json(.sha256), scripts/apply_stock_ssh_findings.py, tests/test_v709.py.
- Small hooks: terminal_window, model_wizard, easy_wizard, pages_main (evidence row), pages_misc (diagnostics line), updater.
- Version strings and version assertions in tests set to 7.0.9.
- Existing terminals, login, SSH transport, flashing and recovery logic are unchanged.

## Verification (2026-12-25)
This was NOT a model-by-model re-check of all records. Official sources were searched for ASUS, Ubiquiti UniFi and Synology only.
18 records were updated or added from them; the others are kept as supplied, including MikroTik and Xiaomi (not re-checked).
No record has a verified hardware revision or stock firmware version, and region is not recorded.

Records: 1002. By status:
- unknown: 936
- ssh_enablement_documented_stock_asuswrt_model_specific_shell_commands_not_vendor_validated: 1
- unsupported_documented_for_exact_model: 4
- routeros_ssh_server_supported_configuration_dependent: 45
- vendor_documented_platform_ssh: 16

Unknown models (936): docs/STOCK_SSH_UNKNOWN_MODELS_7.0.9.csv

## Limits
- Matching is exact model name only; hardware revision and firmware do not select a different profile.
- The command profile follows the Stock/OpenWrt choice (preset from detection).
- OpenWrt installation steps are unchanged; wizards only show the database status.
- Database update needs the update repository in Settings and the two database files on its main branch.
- Not tested: real Windows, real routers, the GitHub Actions build, pip-audit.

## Test results
- 160 test modules run one by one on Linux (offscreen): all pass after the changelog fix; two slow UI modules needed a longer time limit (6 tests in one of them are skipped, as in 7.0.8). A single full-suite run exceeded the sandbox time limit.
- check_all, static_check, audit_scan, scope_check, ruff: pass.
