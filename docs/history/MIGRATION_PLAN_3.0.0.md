# Migration plan 3.0.0
See `docs/migration-guide.md`. Summary: settings schema 2→3 with one-time `.v2.bak`; all other stores unchanged; new files created lazily; no destructive migration; rollback = reinstall 2.0.0 + restore the backup file. Verified by `tests/test_v3_misc.py::SettingsV3Tests`.
