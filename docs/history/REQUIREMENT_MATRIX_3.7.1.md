# Requirement matrix 3.7.1
"TESTED" means tested with simulated routers and fixtures, not on real hardware.

| Master Prompt § | Requirement | Status |
|---|---|---|
| R1 | Brand selector with suggested web address and user name | TESTED |
| R2 | Web login and identification (ubus, Basic/Digest, ASUS, MikroTik); other brands identified from public data only | TESTED |
| R3 | Wired LAN detection (gateway, UPnP, MikroTik discovery, common addresses) | TESTED |
| R4 | Database synchronisation reads official `size` key | TESTED |

## External validation
| Item | Status |
|---|---|
| Windows build (GitHub Actions) | 3.7.0 built; 3.7.1 pending |
| Real routers of each brand | NOT STARTED |
| Database download from the live OpenWrt server | NOT STARTED |
