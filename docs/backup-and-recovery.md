# Backup, restore and recovery

## Backup
Read-only. Over SSH (key login) the app reads `/proc/mtd`, dumps each MTD partition, and creates a configuration archive (`sysupgrade --create-backup`). `backup.json` (schema 2) lists every component with size and SHA-256, the device (profile, revision, board name, OpenWrt version) and the partitions the router listed.
The backup page states exactly what is included and what is missing. A backup is called **complete** only if every listed partition was read and nothing failed; a configuration-only archive is never complete. Older (schema 1) backups cannot prove completeness and say so.

## Restore
Only the **configuration archive** is restored (`sysupgrade --restore-backup`). Flash partitions (bootloader, calibration/ART, firmware) are never written by this app: no verified generic procedure exists.
Restore is allowed only if: the backup integrity holds; profile id and hardware revision equal the selected device; the router's reported board equals the backup's board (if recorded); a configuration archive exists. A different OpenWrt release series only warns. After restore the app tries to confirm the router came back with the expected board; if it cannot, it says "not verified". Hardware verification of the whole flow is pending.

## Recovery Center
Shows step-by-step recovery instructions from the device profile. The built-in TFTP server only starts for profiles that declare `recovery.method = tftp`, with the declared server/client address, file name and image type; the image must be verified, the adapter must carry the declared server IP, and you must confirm. Without a profile block the app shows OpenWrt failsafe guidance only and does not claim TFTP works.

## 3.6.0 notes
- Exporting a backup never replaces an existing file silently; you are asked, and the library refuses by default.
- Encrypted exports need a password of at least 8 characters.
- The recovery image is verified when selected and again immediately before the TFTP server starts; if the file changed, the server does not start. The server appears in the Operation Center while it runs and always stops when you leave the page. A finished transfer only means the router downloaded the file, not that recovery worked.
- After a reflash that did not keep settings, the router's SSH host key changes. The wizard reports *host key changed* and offers to review the new key; approve it only on the direct cable connection to your own router. See Troubleshooting.
