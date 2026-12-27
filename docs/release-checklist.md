# Release checklist
1. `version.json`, `pyproject.toml`, `installer.iss`, README and CHANGELOG show the same new version.
2. `python scripts/check_all.py` and `python -W error::ResourceWarning -m unittest discover -s tests -t .` pass.
3. GitHub workflows `tests`, `build-windows` and `check device profiles` are green.
4. Build log: read `wrote N new profiles`, `completed N bundled profiles`, `FAILED target` and `PROBLEM:` lines.
5. Signing: if certificate secrets are set, check the Digital Signatures tab of the Setup exe, the one-file exe and the installed app. If not, say in the release notes that the build is unsigned.
6. Clean Windows 10 and 11: install, start, export a diagnostic report and read it for private data, uninstall.
7. Hardware results are recorded in `hardware-test-checklist.md`; without them the release says "not verified on hardware".
8. Tag `vX.Y.Z` (equal to `version.json`) and push the tag.

## 6.0.x additions
9. Confirm `build_error_report()` / diagnostic export redacts passwords, tokens, MAC suffixes, serial numbers, and user paths.
10. Confirm all 184 models in `resources/model_details.json` have RAM/flash sizes and `resources/rescue.json` entries (`tests/test_v607.py`).
