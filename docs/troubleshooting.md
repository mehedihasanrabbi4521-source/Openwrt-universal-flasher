# Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Database sync says *offline* | No internet or firewall/proxy | The old database is kept. Retry later; details are in Logs. |
| Database sync says *failed* with HTTP 404 | OpenWrt changed its metadata layout | The app tries `.targets.json` then `targets.json`. Export diagnostics (Logs) and open an issue with the listed URLs. |
| *Some targets failed* after sync | Individual `profiles.json` downloads failed | Press Synchronise again: only the failed targets are fetched. |
| Detect shows *Unknown* | Router needs a login, or runs stock firmware | Enter the router password (OpenWrt only) or select the device manually. |
| "requires a login" note | LuCI refuses anonymous `system board` | Enter user/password; nothing is stored. |
| Upgrade page says it needs a board | No login/SSH data yet | Run Detect with credentials first. |
| SSH test: port open but key login failed | Only a password is set | Install your public key on the router (Dropbear `authorized_keys`), then retry. Password SSH is not used by this app. |
| Preflight blocks flashing | A safety check failed | Read the failing row. Fix the cause (wired connection, right image, checksum). Checks cannot be bypassed. |
| Download fails verification | Corrupt or tampered file | The file is discarded. Retry; if it repeats, do not flash and report it. |
| Window text hard to read | Should not happen: report it | Switch theme; attach a screenshot and the theme name. |
| App closes with "already deleted" | Was a v1.0 bug | 2.0 cancels workers before rebuilding; if it still happens, send the log. |

Logs: *Logs* page (passwords, keys and tokens are redacted) or `%APPDATA%\OpenWrtUniversalFlasher\logs`.

## SSH host key problems (3.6.0)
Messages mentioning *host key not approved or has changed*: the application only connects to routers whose SSH host key you approved (Terminal > Verify host key, comparing the fingerprint shown on the router, e.g. `dropbearkey -y -f /etc/dropbear/dropbear_ed25519_host_key`). After flashing without keeping settings the key legitimately changes: use the wizard's *Review new host key*. If you did **not** reflash the router and the key changed, do not approve it.

## Damaged settings or history files
If a settings, saved-router, operation-history or database file is unreadable, the application starts with defaults and keeps the damaged file next to the original as `<name>.unreadable-<time>`. Nothing is overwritten silently.
