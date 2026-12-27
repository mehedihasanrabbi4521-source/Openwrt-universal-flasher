# AUDIT 3.5.0 — requirement matrix and findings

Environment limits (measured): no network, no PySide6, no ruff, no pip-audit, no Windows, no router. Everything marked **CI** can only be proven by the Windows/Linux workflows; nothing in this file claims a CI run that did not happen.

## Defects found and fixed in this release (with tests)
| Area | Defect | Fix | Test |
|---|---|---|---|
| Recovery (UI) | TFTP started with an unverified image or unchecked PC address; imported profile could enable recovery; server kept running off-page | `recovery/eligibility.py` gate (verified profile + documented TFTP + verified image + address); stop on hide/shutdown | `RecoveryHardeningTests` |
| TFTP server | malformed option / block size raised in the serve thread and silently killed the server | per-request isolation, tolerant decoding | `test_tftp_survives_malformed_requests` |
| Updates | malformed manifest / damaged `pending.json` / missing installer → raw exceptions, `KeyError` at start-up | validated parsing, `UpdateError`/`UpdateFailure` | `UpdateHardeningTests` |
| Install Wizard | Cancel did nothing during automated install | `FlashCancelled`, checks before upload and before `sysupgrade` (last safe point), cancel passed to post-install wait | `test_cancel_before_flash_never_touches_flash` |
| Install Wizard | no step indicator, no persistent safety summary | `flashing/summary.py` + chips + summary line | `test_stepper_and_summary` |
| Dashboard | ignored a connected saved router | uses the observed connection report; saved-router and activity tiles | smoke test |
| Saved routers | SSH password option stored but never implemented | removed; legacy values migrate to key auth | `SshAuthMigration` |
| Release | artifact names, version resource, install/uninstall validation absent | specs, scripts, workflow steps | `tests/test_v3_release.py` |

## Requirement → implementation matrix (status as of this build)
| # | Requirement (3.5.0 prompt) | Status | Evidence / gap |
|---|---|---|---|
| 5 | Audit of Install Wizard, TFTP, update code, dashboard, backup, detection, security | **Done for** TFTP, update/apply/verify, Install Wizard + orchestrator, Dashboard, Recovery page. **Read only for integration:** firmware page internals, pages_misc History/About, networking tools internals | defects above |
| 6/7 | Redesign of all 15 pages, six themes verified under real PySide6 | **Partly.** Shell, Dashboard, Saved Routers, Router Information, Settings, Install Wizard chrome, Logs, Recovery gating are new/changed. Firmware Center, Backup, History, About, Network Tools keep 2.0.0/3.0.0 layouts with the shared components. **No real-Qt rendering was possible** | CI |
| 8 | Detection, saved routers, SSH/HTTPS handling, capability reporting | Done in logic (3.0.0) + SSH password option removed; no stock-vendor adapter exists | tests |
| 9 | Firmware safety | Unchanged strong gates (preflight, exact SHA-256, board match); wizard cancel added | tests |
| 10 | Security | DPAPI (CI test only), redaction, TLS pin, safe archive import, TFTP/update hardening | tests; `pip-audit` CI |
| 11 | Backup/recovery/diagnostics | Done in logic; Recovery gated | tests |
| 12 | Localization | en + bn 100 % (machine-generated, unreviewed). 63 other languages: 12 navigation keys only, English fallback | `translation_report.py`, `test_v3_i18n.py` |
| 13 | Tests incl. real PySide6 | Logic/integration tests run here. Real-Qt tests skipped here (5), run in CI | CI |
| 14/15 | Windows CI, exe, portable ZIP, installer, DPAPI test | **Configured, not executed.** No artifacts exist | `.github/workflows/build-windows.yml` |
| 16 | Documentation | Updated; matches implementation | docs/ |
| 17 | Version 3.5.0 | Done; enforced by `tests/test_v3_release.py` | test |
