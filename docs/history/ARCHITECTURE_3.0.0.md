# Architecture 3.0.0 (additions to 2.0.0; existing layers unchanged)
- `app/vendors` — capability model (`base`), adapters (OpenWrt, generic Linux, hint-only stock vendors, data-only plugins), `Registry.assess(Evidence)` returns the ten independent capabilities with reasons.
- `app/devices/saved.py` — `RouterStore` (JSON, atomic, never secrets) + identification history.
- `app/security/credentials.py` — DPAPI / memory backends behind `CredentialStore`.
- `app/detection/connect.py` — classified connection test, `SessionManager`, `wait_for_router`; `discovery.py` — bounded private subnet sweep; `ubus_http.py` — HTTPS with validation or pinning.
- `app/backup/portable.py` — export/import/encryption/retention. `app/database/custom.py` — profile import/export with forced downgrade of trust. `app/firmware/offline.py` — offline import.
- `app/core` — `crash.py`, `logview.py`, settings schema 3 + migration. `app/networking/report.py` — diagnostics report.
- `app/ui` — `navmodel` (pure), `icons`, `shell` (Sidebar, HeaderBar), `pages_routers`, `settings_v3`; `MainWindow` composes shell + pages, saves geometry, cancels workers on close.
Dependency rule: logic modules import no Qt; UI imports logic. Long operations run in `run_async` workers that check their owner before calling back.
