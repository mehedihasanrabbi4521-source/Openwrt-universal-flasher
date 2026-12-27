# Real-router validation checklist (none of these has been executed)
Run once per router model before setting `hardware_tested: true` in a profile. Record results in the profile's pull request; do not mark a step passed without evidence.

1. Detection: PC on LAN port; app lists the router as a candidate; with SSH key installed, `ubus call system board` data populates identification and board ID matches the profile's `supported_devices`.
2. Backup (router already on OpenWrt): all MTD partitions dumped, sizes equal `/proc/mtd`, `backup.json` validates, calibration partition (`art`/`factory`) present and non-empty.
3. Download: image downloads from downloads.openwrt.org; SHA-256 matches `profiles.json`.
4. Preflight: confirm each critical check blocks when its condition is broken (wrong revision, tampered file, wrong board).
5. `sysupgrade-ssh`: image upload, `sysupgrade -T` accepts it, flash runs, router reboots, app reports `verified` with the expected version and board.
6. Settings reset path (`-n`): router returns on 192.168.1.1 and the app still verifies it (SSH key may be absent: expect `reachable_unverified`).
7. Failure paths: unplug the cable during upload (expect error, no flash started); cancel during wait (expect `cancelled`).
8. Wi-Fi: leave `wifi_verified` unset unless the full procedure above is repeated over Wi-Fi without loss of the router.
9. TFTP recovery (only for devices with a `recovery` block): server binds to `server_ip`, router fetches the named file, transfer completes, router boots. Windows Firewall prompt handled.
10. Installer/update (needs signing): install signed build, check signature in file properties, publish a higher version, confirm update downloads, verifies, installs, settings and backups preserved; simulate a failed installer and confirm the app reports the failed update and rollback restores the snapshot.

## 2.0 additions (none executed)
11. Live endpoints: `.versions.json`, `<release>/.targets.json`, one `profiles.json`, and the IEEE OUI CSV download; record the exact URLs that answer.
12. LuCI/ubus login: `system board` over `/ubus` with password login returns board, release, target on a real OpenWrt router; anonymous call behaviour recorded.
13. Upgrade flow: sysupgrade to the next release with and without keeping settings; app reports *verified*; downgrade across a series; interrupted upload leaves the router untouched.
14. Config restore: restore a configuration archive; router returns; app verifies board.
15. Backup completeness: manifest `expected_partitions` equals `/proc/mtd`.
16. Network tools: ping monitor against the router, port check, SSH key test, LuCI test on a real LAN.

## 5.7.x additions (none executed)
17. Install wizard: the chosen method matches the router's state; unverified profiles are never flashed automatically.
18. Automatic PC IP: set and restore on DHCP and static adapters, including a cancelled UAC prompt.
19. Pre-checks: unplugged cable, blocked firewall and missing Npcap are each reported.
20. After-install setup: password, Wi-Fi and PPPoE work after a reboot.
21. Rescue and return-to-stock advice matches the official page for the model.
22. Generated profiles: board detection picks the right model and revision.

## 6.0.x additions (none executed)
23. Easy install model detection: confirm mismatch stops before flashing and web-upload guides with Reset pause without requiring a static PC IP.
24. Rescue steps: verify TFTP/serial/failsafe recovery steps on real hardware for target models; never auto-flash a bootloader without a confirmed hardware report.
25. Error report export: trigger a simulated failure, export the error report, and verify zero secrets/MACs/serials/paths leak.
