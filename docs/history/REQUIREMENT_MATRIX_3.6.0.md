# REQUIREMENT_MATRIX_3.6.0

Status words: TESTED = automated tests pass in the development environment (Qt stand-in, simulated routers, real local servers where noted). VERIFIED is reserved for evidence from real PySide6, Windows or hardware, which does not exist yet, so no row is VERIFIED.

## Implementation requirements
| Master Prompt § | Requirement | Status |
|---|---|---|
| 4.1 | UI redesign: Firmware Center, Backup & Restore, History, About, Network Tools on shared section/empty-state components; all 18 pages construct and run their handlers (stand-in tests); real-Qt render tests prepared for CI | TESTED |
| 4.3 | Source audit: reproducible scan of all 109 files under app/ (0 unallowed findings, with negative tests) + 33 silent-except sites, thread/timer lifecycle and parsers reviewed + deep reads listed in AUDIT_3.6.0.md; 14+ defects fixed with regression tests. Not every line of every module was read by hand (stated in the audit) | TESTED |
| 4.5 | Localization: tiered measured coverage; en+bn complete; 12 languages with all 35 core labels and all 34 safety texts (machine-generated, review registry empty); validated translator export/import workflow; placeholder/RTL/length tests | TESTED |
| 5 | Architecture: shared worker runner with cancellation and operation tracking, safe loaders, monitors stop on hide/exit, no duplicate pollers | TESTED |
| 6 | Shell: collapsible sidebar with elided long labels, header router + operation indicator, shortcuts, searchable settings, consistent confirmations | TESTED |
| 6b | Themes: six distinct palettes, WCAG contrast rules incl. status colours, focus ring, input borders; QSS limited to palette tokens; states defined (automated tests) | TESTED |
| 7 | Dashboard: live/stale/cached/local/unavailable labels, last-known saved router, no invented data | TESTED |
| 8 | Router management: profiles, groups, tags, notes, per-router timeout, search/filter, SSH key generation, host-key fingerprint approval, no plaintext secrets | TESTED |
| 9 | Router health: parsers, SSH/ubus access with fixed commands, stoppable monitor, panel on Router Information, unavailable shown honestly | TESTED |
| 10 | Device database: search/filter incl. revision and compatibility state, five states, last-verified, sources, safe import/export, snapshots and imports can never become verified | TESTED |
| 11 | Firmware Center: official metadata, search, download/progress/cancel, offline import, SHA-256+size, evidence matching, duplicates, library, safe delete, content inspection | TESTED |
| 12 | Install wizard: preflight (checksum, content, board, capacity, backup), confirmation, upload hash check on the router, re-verify before upload, post-install health, host-key review, failure-specific guidance | TESTED |
| 13 | Upgrade/downgrade/reinstall: change planner, no forced flags, keep-settings rules, backup and health checks | TESTED |
| 14 | Backup/restore: validated encrypted export (AES-256-GCM), no silent overwrite, retention, restore compatibility checks, secret protection | TESTED |
| 15 | Recovery: eligibility (verified profile + documented TFTP), image verification and re-verification before serving, interface checks, server tracked and always stopped | TESTED |
| 16 | Network tools: ping monitor, ports, DNS, ARP, adapters, SSH/LuCI/reachability, traceroute, HTTP/HTTPS (verified TLS), subnet calculator, exportable report | TESTED |
| 17 | Network topology: discovered vs manual kept apart, refresh, export (no overwrite) | TESTED |
| 18 | Terminal: single-command SSH execution, key auth, strict host keys, classification and confirmation, redaction, output cap, honest cancellation; documented as not an interactive shell | TESTED |
| 19 | Operation Center core: persistence, interrupted recovery, per-router conflict prevention, cancellation only when safe, redaction | TESTED |
| 19b | Operation Center UI, header indicator and worker/recovery integration | TESTED |
| 20 | Update management: version check, hash/size and Authenticode thumbprint verification, staging, rollback (3.5.0 pipeline reviewed in the audit; refuses unpinned/unverified packages) | TESTED |
| 21 | Diagnostic export: exact preview, redaction, no overwrite | TESTED |
| 22 | Security: strict SSH host keys, DPAPI-backed credentials (never clobbered), TLS pinning review, backup crypto, archive extraction, path safety, imports hardened, redaction; fixed all findings possible without external access | TESTED |
| 24 | Tests: 450+ automated tests, ResourceWarnings as errors, fuzz tests, static checks, audit scan; real-PySide6/Ruff/pip-audit/Windows jobs configured in CI | TESTED |
| 26 | Documentation: README, user guide, installation, security, troubleshooting, compatibility, firmware, backup/recovery, testing, architecture, release, known limitations, localization status | TESTED |
| 27 | Version 3.6.0 consistent across metadata, installer, docs and tests | TESTED |
| 29 | Release tooling: source package builder with completeness gate and clean-extraction verification; CI release workflow; checksum generation | TESTED |

## External validation (to be performed by the project owner; see EXTERNAL_VALIDATION_CHECKLIST.md)
| # | Validation | Why it is open |
|---|---|---|
| E1 | Run `tests.yml` on GitHub (Windows + Linux with real PySide6) and fix any failure | tests/test_ui.py, tests/test_ui_v36_real.py, Ruff, pip-audit, DPAPI test have never been executed by the developer |
| E2 | Run `build-windows.yml` / tag `v3.6.0`: exe, Portable.zip, Setup.exe, SHA256SUMS.txt | No Windows artifact exists in the source package |
| E3 | Install, launch, use and uninstall on a clean Windows 10/11 machine (OpenSSH client present) | Includes DPAPI credential round trip |
| E4 | Visually inspect all six themes, RTL (Arabic), 125-200% DPI scaling and window resizing | Only measured contrast and constructed widgets were verified |
| E5 | Hardware tests per `docs/hardware-test-checklist.md` on a router you can afford to recover | No physical router was available; no hardware compatibility is claimed |
| E6 | Native-speaker review of any translation you intend to present as reviewed; record in `resources/translations/review.json` | All non-English text is machine-generated |
| E7 | Optional: signing certificate secrets and pinned update thumbprint; live check of OpenWrt/IEEE endpoints | Builds are unsigned without them; no network was available during development |
