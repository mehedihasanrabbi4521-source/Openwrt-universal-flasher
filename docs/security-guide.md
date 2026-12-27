# Security guide (3.5.0)
- **Credentials**: typed into password fields and stored only through the credential store. Windows: DPAPI (current user), opaque blobs in `credentials.dat`. Elsewhere: memory only. Never written to settings, saved-router files, history, logs or crash reports (`security/redact.py` is applied again on display and export).
- **TLS**: HTTPS to routers validates certificates normally. A self-signed router certificate is accepted only if its SHA-256 fingerprint was pinned by the user.
- **Network scope**: tools and discovery contact only private LAN addresses; public, loopback and multicast targets are refused. Host names must resolve to a private address.
- **Profiles**: imported profiles are forced to `unverified`, automation is downgraded to guided and `hardware_tested` cleared, on import and on every load.
- **Firmware**: official sources only, exact SHA-256 and size, image type must match the method; offline imports are verified or flagged.
- **Backups**: validated before export; optional AES-256-GCM (scrypt key); imports check names, sizes and every component hash before anything enters the backup folder; retention deletes only folders holding `backup.json`.
- **Crashes**: redacted reports in `crashes/`; no telemetry.
- **Recovery server**: serves one file, to one expected client, under the profile's file name, only for a verified profile with a verified image; malformed requests cannot stop it; it stops when you leave the page.
- **Updates**: manifests are strictly validated; installers must match SHA-256/size and a pinned Authenticode thumbprint, otherwise nothing is run.


## 3.6.0 changes

- **SSH host keys.** Trust-on-first-use (`StrictHostKeyChecking=accept-new`) was removed. Every SSH/SCP command (backup, restore, sysupgrade, terminal) now uses `StrictHostKeyChecking=yes` against an application-owned `known_hosts` file. A key is added only after you compare the displayed SHA-256 fingerprint (Terminal page, "Verify host key"). A changed key is refused with an explanation. Routers must be saved with an SSH key to use the terminal.
- **Terminal.** One command per connection, no pty, no forwarding, key authentication only, output capped at 256 KiB, redacted. Commands are classified read-only / modifying / dangerous; only known read-only commands run without confirmation, and unknown commands are never treated as read-only. Cancelling stops waiting locally; a command already started on the router may still finish.
- **Backup passwords** for encrypted exports must be at least 8 characters (AES-256-GCM, scrypt key derivation, header authenticated).
- **Diagnostic report** shows exactly what will be written, removes secrets, optionally masks MAC suffixes and user names in paths, and refuses to overwrite files.
- **Imported device profiles** can never claim verification, partial verification or a verification date.
- **Per-router timeouts** are bounded (0 = default, otherwise 2-120 s).

Not yet done (see AUDIT_3.6.0.md): certificate pinning review beyond existing tests, update-staging review, Windows DPAPI execution on a real Windows machine.
