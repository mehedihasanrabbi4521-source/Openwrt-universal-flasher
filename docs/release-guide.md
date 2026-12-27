# Release guide
1. `python scripts/check_all.py && python -m unittest discover -s tests -t .` (also green in the Windows and Linux CI jobs).
2. Tag `v3.5.0`; the release workflow builds the PyInstaller folder, portable ZIP, one-file exe and Inno Setup installer, installs/launches/uninstalls the installer, runs `scripts/validate_release.py` on `windows-latest`, writes SHA-256 checksums and the update manifest.
3. Verify the installer and portable package on a clean Windows machine. Signing happens only if a certificate secret is configured; otherwise the build is unsigned and says so.


## 3.6.0 release procedure

1. `python scripts/check_all.py && python -W error::ResourceWarning -m unittest discover -s tests -t .` locally.
2. Push to a GitHub repository with **Actions enabled**. The `tests` workflow (Windows + Linux real PySide6, Ruff, pip-audit, static checks) must be green. This is the first point at which the real-PySide6 tests (`tests/test_ui_v36_real.py`), Ruff, pip-audit and the DPAPI test actually run.
3. Tag `v3.6.0` (must equal `version.json`). `release.yml` calls `build-windows.yml` on `windows-latest`, which builds the one-folder app, the one-file exe, the Inno Setup installer and the portable zip, runs an install/launch/uninstall check, writes `SHA256SUMS.txt` and runs `scripts/validate_release.py`. Required names: `OpenWrt-Universal-Flasher-3.6.0-Setup.exe`, `-Portable.zip`, `OpenWrt-Universal-Flasher-3.6.0.exe`.
4. Optional signing: repository secrets `WINDOWS_CERT_PFX_BASE64` and `WINDOWS_CERT_PASSWORD`. Without them the artifacts are **unsigned**. The application only treats an update as trusted when its Authenticode thumbprint is pinned in `app/updates` configuration; with no pinned thumbprint updates are refused (manual update only).
5. Source package: `python scripts/make_source_zip.py --verify` builds `OpenWrt-Universal-Flasher-3.6.0-Final.zip` plus a `.sha256`. It **refuses** while `REQUIREMENT_MATRIX_3.6.0.md` has any row that is not TESTED/VERIFIED, excludes caches/secrets/build output, and with `--verify` extracts cleanly and runs the checks and tests. `--allow-incomplete` creates a differently named INCOMPLETE-SNAPSHOT instead.
6. Verify the installer and portable package on a clean Windows machine and, if possible, on real routers (see `hardware-test-checklist.md`). Nothing in the CI proves hardware compatibility.
