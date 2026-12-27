# AUDIT 3.6.0

**Summary.** All 109 Python files under `app/` are covered by a reproducible AST scan (`scripts/audit_scan.py`, 0 findings outside written allowances, also run in CI). Beyond that, the modules listed under *Read in depth* were read by hand, as were all 33 silent-exception sites, every thread/timer lifecycle, and every parser of external data (fuzz-tested). 14+ defects were found and fixed, each with a regression test. **Not every line of every module was read by a human**; the scan and tests are the safety net for the rest. Windows-only code and real-Qt behaviour could not be executed here.

Scope and honesty: 103 Python modules under `app/`. "Read" = the code was read for the stated concerns. "Scanned" = covered only by the automated
pattern scan (shell=True, eval/exec, pickle, unverified TLS, subprocess use, bare except, plain http, unsafe temp/random) and the parser fuzz test.
Nothing was run on real PySide6, Windows or a router (see DEVELOPMENT_CHECKPOINT.md). Findings below are real defects found and fixed, each with a regression test.

## Defects found and fixed
| # | Area | Finding | Fix | Test |
|---|---|---|---|---|
| 1 | SSH (flashing, backup, restore) | `StrictHostKeyChecking=accept-new` silently trusted the first key | strict checking against an app-owned known_hosts; fingerprint approval UI; clear error | test_v36_terminal_session |
| 2 | Install wizard | After a reflash without keeping settings the SSH host key legitimately changes; strict checking would have produced a vague failure | dedicated `hostkey_changed` outcome, explicit review dialog, no-wait recheck | test_v36_post_install |
| 3 | Recovery TFTP | socket leaked when `bind` failed | close on failure | test_v36_operations |
| 4 | Credentials (DPAPI file) | an unreadable `credentials.dat` was treated as empty and the next save destroyed all secrets | damaged file is set aside; refuse to overwrite if it cannot be set aside | test_v36_router_profiles |
| 5 | Settings, saved routers, operation history | JSON that is valid but not an object (`[]`, `null`, `5`) crashed start-up (AttributeError/TypeError); damaged files were overwritten by the next save | shared `core/safeio.py`: tolerant load, damaged file kept as `*.unreadable-<time>` | test_v36_safeio |
| 6 | History / download SQLite | a corrupt database file crashed start-up | `open_sqlite`: set aside and recreate | test_v36_safeio |
| 7 | Profile store | `state.json` containing `null` crashed | type check, rebuild from snapshots | test_v36_safeio |
| 8 | Catalog version list, signature check, IEEE OUI CSV, Windows adapter/neighbour parsers | unexpected exceptions on malformed or empty (`null`) data; PowerShell prints `null` for "nothing found" | per-entry tolerance, own error types | test_v36_parser_fuzz |
| 9 | Backup encryption | any non-empty password accepted | minimum 8 characters (library + UI) | test_v3_backup_portable |
| 10 | Device profile import | imported profiles could carry verification fields | stripped on import; 5-state model never promotes | test_v36_device_states |
| 11 | Router profile dialog | password sent over plain HTTP with no warning | visible warning while HTTPS is off | (UI text; stand-in only) |
| 12 | Topology export, profile snapshot writer | overwrote existing file / non-atomic write | refuse overwrite; atomic replace | test_v36_topology_export_library |
| 13 | UI helper `card()` | would have passed a QLayout to `addWidget` (a TypeError in real Qt that the stand-in hides) | layouts hosted in a widget | test_v36_ui_tools.DesignSystem |
| 14 | Test suite | unclosed sockets, HTTP server and temp dirs in tests | fixed; suite passes with ResourceWarning as error | whole suite |

## Reviewed with no defect found
* TLS (`detection/ubus_http.py`): certificate verification is disabled in exactly two places, both followed by an exact SHA-256 comparison (pinning) or used only to read the fingerprint for the user. Default is full verification.
* Update pipeline (`updates/verify.py`, `apply.py`): HTTPS source, hash+size check, Authenticode thumbprint pinned, re-verified immediately before launch, snapshot before install, state reconciled at start-up. If no thumbprint is pinned, updates are refused (safe default).
* Firmware download (`firmware/download.py`): official HTTPS hosts only, redirects re-checked, no credentials in URL, safe file name, file published only after SHA-256 and size verify, resume via `.part`.
* Backup export/import (`backup/portable.py`): AES-256-GCM, scrypt, authenticated header; entry names validated, count and size bounded, validated before use.
* Subprocess (`security/proc.py`): allow-listed executables, `shell=False`, timeouts; new cancellable runner caps output.
* Crash reports: redacted; contain no settings or credentials (they do contain local paths).

## Additional fixes found late in this cycle
| Area | Finding | Fix | Test |
|---|---|---|---|
| Theme accessibility | Arctic success green below 4.5:1 on input surfaces; form-control borders 1.26-1.29:1; no placeholder colour | palette fix, `border_input` token (>=3:1 on every surface), validator extended | test_v36_themes |
| Sidebar | long translations were clipped | elision + tooltip | test_v36_shell_logic, real-Qt test |
| Profile snapshots | a downloaded snapshot file could carry `verified`/automation | demoted to unverified/manual on load | test_v36_device_states |
| Upload integrity | no check that the copy on the router equals the verified image | remote `sha256sum` compare, fail closed; re-verify before upload | test_v36_upload_integrity |
| Recovery | image verified at selection but not when serving | re-verified immediately before start | test_v36_netdiag |
| Backup export | silently replaced an existing file | refuse unless confirmed | test_v3_backup_portable |
| Router dialog | new buttons referenced missing methods (caught by constructing the dialog) | fixed; construct-everything tests added | test_v36_ui_tools |

## Read this cycle (in depth)
terminal/*, monitoring/*, core/{operations,export,provenance,safeio,settings,crash}, security/{credentials,proc,paths,redact}, devices/saved, database/{profiles,custom,store,history,updater}, backup/portable, flashing/{ssh_sysupgrade,post_install,orchestrator (post-install parts)}, updates/{verify,apply (launch)}, firmware/{download,library,matching,transfer}, networking/{topology,diagnostics}, detection/{ubus_http,network (parsers),oui (parser)}, recovery/tftp (start/stop).

## Covered by the automated scan and tests only (not read line by line)
vendors/*, themes/*, localization (loader was read), detection/{discovery,identify,connect (timeouts read)}, firmware/{catalog (parser fixed), metadata, lifecycle, integrity, offline (partially)}, recovery (other than tftp), flashing/{methods,safety,summary,upgrade}, database/{sync,refresh,search}, ui/* (structure and call signatures checked against the shared components; behaviour not exercised with real Qt).

## Known open items
* Windows-only code (DPAPI via ctypes, PowerShell parsers, DWM effects, ShellExecute) has never been executed in this environment.
* TLS pinning and update staging have tests from 3.5.0 but were not exercised against real servers here.
* Crash reports include local file paths (user name).
* The terminal runs one command per connection; it is not an interactive shell.
* Plain-HTTP ubus login remains possible (warned, not blocked) because many stock routers offer nothing else.
