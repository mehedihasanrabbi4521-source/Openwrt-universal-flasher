# Migration guide 2.0.0 → 3.0.0
- **Settings** (`settings.json`): schema 2 → 3. New keys take defaults; the old file is copied once to `settings.v2.bak`. Unknown or wrongly typed values are ignored and ranges are clamped.
- **Database, history, backups, downloads**: unchanged formats; no migration needed.
- **New files**: `routers.json` (saved routers, no secrets), `credentials.dat` (Windows only), `custom_profiles.json`, `crashes/`, optional `vendor_plugins/*.json`.
- **Dependency**: `cryptography` (backup encryption, tests).
- **Rollback**: reinstall 2.0.0 and restore `settings.v2.bak` as `settings.json`; the new files are ignored by 2.0.0.
