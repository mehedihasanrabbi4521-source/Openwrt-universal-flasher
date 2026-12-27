# Firmware guide

## Sources
Metadata comes only from official OpenWrt hosts: `downloads.openwrt.org` (`.versions.json`, `<release>/.targets.json`, `<release>/targets/<target>/<subtarget>/profiles.json`) and the official documentation (`openwrt.org/toh`, `openwrt.org/docs/guide-user/installation`). No third-party mirrors are used. Endpoint layout was implemented from OpenWrt's published structure; **live verification against the real servers is still pending** (see `REMAINING_TASKS.md`).

## What the database holds
Device records (manufacturer, model, hardware revision, profile id, target, subtarget, supported board names, image types) generated from official profile metadata. Generated records are always **unverified**; a record becomes **verified** only through a reviewed device profile in `device_profiles/`. The app never labels an unverified device as verified.

## Image types
- **factory**: flashed from the vendor firmware's own updater (stock → OpenWrt).
- **sysupgrade**: flashed from a running OpenWrt (upgrade, downgrade, reinstall).
- **initramfs**: RAM image, does not install anything permanently.
- **recovery**: bootloader/recovery-mode image.
They are not interchangeable; the app classifies by file name and never offers a type that the selected method cannot use.

## Integrity
Every download is HTTPS-only, host-restricted, resumable, and must match the SHA-256 and size from official metadata before it is kept. A file that fails is deleted. A flash is refused if the file no longer matches.

## Releases
Stable, old stable, release candidates and snapshots can be searched. Snapshots and RCs are labelled and carry warnings. Support status (supported/older) follows `.versions.json`.

## 3.6.0: how local files are judged
The Firmware Center lists the files in the download folder with their SHA-256. A file gets one of these labels:

| Label | Evidence |
|---|---|
| Verified: official image for the selected device | SHA-256 and size equal an image in official metadata, and the metadata's profile, target and board identifiers agree with the selected device |
| Official image, but NOT for the selected device | hash matches official metadata of a different device |
| Matches an earlier verified download | hash and size equal a download this application verified earlier (re-check against the catalog for your device) |
| MISMATCH: do not flash | the file name equals an official image but the hash differs |
| Unmatched, compatibility unknown | no evidence either way |

A file name is never evidence. "Check against official catalog" fetches official metadata for the selected device (up to the 8 newest releases) and needs network access. Content inspection additionally flags files that are clearly not firmware (web pages, archives, blank files); the preflight blocks those even if a checksum was supplied. Immediately before upload the file is hashed again, and after upload the copy on the router is hashed with `sha256sum` and compared; if the router cannot hash it, nothing is flashed.
