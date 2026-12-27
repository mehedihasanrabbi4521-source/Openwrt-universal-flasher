# Known limitations (3.5.0)

Not validated in the development environment: real PySide6 rendering (only a Qt stand-in was available), Windows DPAPI, PyInstaller and Inno Setup builds, live OpenWrt endpoints, any real router. These run in CI (`.github/workflows`) and must be confirmed from the CI results.

- No stock-firmware vendor login or flashing adapter exists. Those vendors are hint-only.
- Password-only SSH is not supported for backup or flashing; SSH key authentication is required.
- Only 2 of 65 languages (English, Bengali) are complete. Bengali is machine-generated and not reviewed by a native speaker. The other 63 show English for everything except a few navigation strings.
- The password-protected backup is held in memory while encrypting/decrypting (limit 1 GiB).
- Subnet discovery is a TCP sweep of at most a /24 on web ports; it finds candidates only.
- Self-signed router certificates are accepted only after the user pins the SHA-256 fingerprint.
- Installers are not code-signed unless a certificate is configured in CI.
- The UI redesign (shell, new pages, settings) has been checked for logic and names with a Qt stand-in, not visually. Check layouts, themes, RTL and High-DPI on Windows.

## Added in 3.5.0 review
- **Not run at all in this build:** Windows CI, the Windows exe / portable ZIP / installer, real-Qt tests, DPAPI, ruff, pip-audit. The sandbox had none of them. The workflow `.github/workflows/build-windows.yml` performs them; treat its result as the only evidence.
- Firmware Center, Backup, History, About and Network Tools were not given new layouts in 3.5.0; they use the shared design system.
- Recovery is offered only for verified profiles that document TFTP. No shipped profile is hardware-verified, so in practice recovery shows guidance only until a profile is verified.
- SSH password authentication is not supported (option removed).


## 3.6.0 (current state)
- **No real-PySide6, Windows, DPAPI, Ruff, pip-audit or hardware validation has been performed in the development environment.** The real-Qt tests (`tests/test_ui_v36_real.py`, `tests/test_ui.py`) exist and run in CI only. Everything else in the suite uses the Qt stand-in or simulated routers.
- The terminal runs one command per connection (not an interactive shell); stopping only ends the local connection.
- Topology uses Windows PowerShell queries for the local side; elsewhere it reports the failure instead of guessing.
- Translations: English and Bengali are complete (Bengali machine-generated, unreviewed). 12 more languages have the 35 core menu/button labels only (machine-generated, unreviewed); all other text, including every safety and confirmation dialog, is shown in English for them. The other 51 languages have only a handful of navigation strings. See `docs/localization-status.md` (generated from the files).
- Firmware inspection recognises generic containers and rejects obviously wrong files; it does not parse vendor-specific headers. Compatibility comes from official metadata, never from content.
- Update installation is only offered for packages that pass hash and Authenticode-thumbprint checks; with no pinned thumbprint, updates are manual.
- Plain-HTTP ubus login stays possible (with a warning) because many stock routers offer nothing else.
- Physical recovery, flashing and post-install checks have not been tested on real routers.
