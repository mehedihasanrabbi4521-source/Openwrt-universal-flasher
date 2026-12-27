# Developer guide

Layers (UI never contains business rules):
- `app/core`: settings (validated, atomic), version, diagnostics, branding.
- `app/database`: `store` (snapshots + SHA-256 + fallback), `sync` (retry, offline/404 classification, incremental repair), `search` (manufacturer→model→revision), `profiles`, `history`.
- `app/firmware`: `catalog` (official URLs, `TargetListError`), `metadata` (image classification), `download` (verified, pausable), `transfer` (speed/ETA, history, storage), `lifecycle` (version logic, change plan, sysupgrade preflight), `recommend`.
- `app/detection`: `network` (adapters/ARP), `oui` (IEEE list), `ubus_http` (password login, read-only), `identify` + `pipeline` (evidence → confidence).
- `app/flashing`: `safety` (critical checks), `methods`, `ssh_sysupgrade`, `upgrade` (gated OpenWrt→OpenWrt flow), orchestrator.
- `app/backup`: `acquire`, `validate` (manifest, report, restore checks, history), `restore` (config only).
- `app/networking/tools.py`: ping/DNS/ports/subnet with a private-LAN guard.
- `app/ui`: `components` (cancellable `run_async`), `widgets_v2` (animated widgets, selector), pages. `themes/palettes.py` holds tokens and the WCAG gate.

Rules: network/subprocess work only via `run_async` (UI-thread delivery, cancelled before window rebuild); no hard-coded colours (use tokens); every new string goes in `resources/translations/en.json` (a test fails otherwise); new safety-relevant behaviour needs a test that proves it blocks.

Checks: `scripts/check_all.py`, `scripts/static_check.py`, `scripts/scope_check.py`, `python -m unittest discover -s tests -t .`. CI additionally runs real-Qt tests on Windows.
