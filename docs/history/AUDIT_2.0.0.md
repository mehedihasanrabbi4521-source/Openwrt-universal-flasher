# AUDIT_2.0.0 (3.0.0 work, Phase 1-2 — in progress)

Measured facts only. Items marked TODO are not yet audited.

## Environment (this sandbox)
Python 3.12.3; no PySide6, no pytest, no ruff/pip-audit, no network (pip cannot download). Tests run with `python3 -m unittest discover -s tests -t .`.
Consequence: real-Qt tests, ruff, pip-audit, PyInstaller, Inno Setup cannot run here and must be delegated to Windows CI.

## Baseline test run (unmodified 2.0.0)
186 tests: OK, 4 skipped (real-Qt: tests/test_ui.py, RealQt class in test_ui_lifecycle.py, two in test_ui_smoke.py use `skipIf(REAL)`/`skipUnless(REAL)`).
A traceback was printed during the "passing" run: a worker thread raised TypeError in `dns_lookup` — the tests passed while the defect was live.

## Defect 1 — DNS resolver (app/networking/tools.py) — FIXED
Cause: `work()` only caught `OSError`. A resolver returning None, or any non-OSError, raised inside the daemon thread. The timeout path made it worse: the thread woke after `dns_lookup` had returned and failed unobserved.
Fix: validate the result, catch `Exception` in the worker, return a normal `DnsResult.error`.
Regression tests: `DnsRegressionTests` (None result, unexpected exception, late wake-up after timeout asserts no thread exception via `threading.excepthook`).
After fix: 189 tests OK, 4 skipped, no traceback.

## Defect 2 — Translations (measured from resources/translations/*.json)
65 language files + languages.json; `en.json` has 519 keys. Every other language file contains only 12 keys (nav labels), i.e. 2.3% coverage — **Bengali included (12/519)**. "65 languages" is a registration count, not coverage. English and Bengali must reach 100% (Master Prompt §7); other languages fall back to English and must be reported as such.

## Size / shape
app/ ≈ 4,500 lines Python across ~55 modules, UI ≈ 1,770 lines. Several modules are dense one-liners; UI split pages_main / pages_v2 / pages_misc / pages_install / pages_firmware / pages_backup_recovery plus components.py and widgets_v2.py (design system is not yet unified — TODO confirm).

## Known gaps carried from 2.0.0 docs (not yet re-verified here)
Recovery Center not reworked; password-only SSH unsupported; no verified device profiles; no restore executor; host-key fingerprint not shown; live endpoints never fetched; no Windows build ever produced.

## TODO in Phase 1
Read every module; map screens/workers/DB schema; review OUI/ubus/SSH/TFTP; list dead code and unsafe assumptions; document current UI before redesign.

## Findings added during 3.0.0 work
- Defect 3 — Device Database page: the Update / Full re-download / Rollback button row was built but never added to the layout (buttons unreachable). Fixed.
- Defect 4 — `tests/test_ui_smoke` Qt stand-in returns truthy objects for every call; loops like `while layout.count()` never end under it. New code uses `range(count())`.
- Only login mechanism in 2.0.0 was LuCI ubus; no stock-vendor adapter existed. Unchanged by design (see docs/supported-vendors.md).
- Real-Qt tests (4 in 2.0.0, 5 now) are skipped here and are run by the added `qt-linux` and existing Windows CI jobs.
- Not re-audited line by line: pages_install, pages_firmware internals, recovery TFTP server, update/apply code. They were read for integration only.
