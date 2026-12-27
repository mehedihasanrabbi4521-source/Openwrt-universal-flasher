# Signing and release setup (one-time)
1. Create the GitHub repository and push this tree.
2. Edit `resources/update_config.json`: `"repo": "<owner>/<repo>"`.
3. Obtain a code-signing certificate (PFX). Never commit it. Base64 it: `certutil -encode cert.pfx cert.b64` (strip header/footer lines) and add GitHub repository secrets `WINDOWS_CERT_PFX_BASE64` and `WINDOWS_CERT_PASSWORD`.
4. Get the SHA-1 thumbprint (`Get-PfxCertificate cert.pfx | Select Thumbprint`) and put it in `update_config.json` → `"thumbprints": ["<THUMBPRINT>"]`. Commit.
5. Release: bump `version.json` and `pyproject.toml` together, add a `CHANGELOG.md` section (newest first), commit, `git tag vX.Y.Z && git push --tags`. The workflow builds, signs, verifies, and creates a new release; it refuses to run if the release already exists or the tag differs from `version.json`.
6. Renewal: add the new thumbprint to the list before the old certificate expires; keep both for one release cycle. Update checks accept any pinned thumbprint.
Without secrets the build is unsigned; while `thumbprints` is empty the updater accepts it after a size and SHA-256 check. SmartScreen warnings persist until the signing identity gains reputation (EV certificates avoid this).
