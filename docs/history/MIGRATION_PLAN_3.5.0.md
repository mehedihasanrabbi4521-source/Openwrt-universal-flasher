# Migration plan 3.5.0
From 3.0.0: no data-format change. `routers.json` entries with `ssh_auth: "password"` are read as `key` and rewritten on the next save. Settings schema stays 3. From 2.0.0: see `docs/migration-guide.md` (schema 2→3). Rollback: reinstall the previous version; no file is removed by the upgrade.
