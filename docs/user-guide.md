# User guide

**Safety first.** Flashing the wrong image can permanently damage a router. The app blocks any flash whose checks fail; there is no override. Use Ethernet, a stable power supply, and never unplug the router while it is flashing.

## Dashboard
Shows only measured facts: router status, device, address and connection type, installed OpenWrt version, device-database state and last synchronisation, backup state and network health. Anything not measured reads **Unknown**, **Not connected**, **Not checked** or **Not verified**. "Newer stable release" is only a hint: it is not verified for your exact device until you use the Firmware Center.

## Detect Router
1. *Refresh* lists network adapters and gateway candidates (Ethernet and Wi-Fi). Pick the router, or type its LAN IP (only private addresses are accepted).
2. Optional: enter the router user/password. The password is used once for a read-only login (`ubus` over HTTP) and is never stored or logged.
3. *Identify* combines independent evidence and reports a confidence level:
   - **Confirmed**: the router itself reported a board name that matches exactly one database entry and the revision is established.
   - **Probable / Possible**: partial evidence; you must confirm the model/revision.
   - **Unknown**: nothing reliable. Use manual selection.
A MAC-address vendor is only a hint and never identifies a model.
4. Manual selection: search or pick Manufacturer → Model → Hardware revision. Every revision is a separate entry and is never chosen for you when several exist.

## Firmware Center
Search without a router: filter by manufacturer, model, revision, profile, target/subtarget, verified status and image type (factory, sysupgrade, initramfs, recovery). Choose a device, then *Find firmware*; only images whose profile id equals the selected device's OpenWrt profile are shown, with version, channel, support status, size and SHA-256. Downloads show speed and ETA, can be paused and resumed, are verified (SHA-256 and size) before they are kept, and are logged in the download history. Storage lists files and removes partial downloads.

## Install OpenWrt (stock firmware)
The wizard walks through: device → revision → image → backup → compatibility checks → procedure → verification. Only methods declared in a **verified** device profile can be automated; otherwise the app gives guided instructions with the official documentation. *Factory*, *sysupgrade*, *recovery* and *initramfs* images are never interchangeable.

## Upgrade / Downgrade / Reinstall (router already on OpenWrt)
Requires a detected board (login) and a selected device whose profile lists that board. The app lists only releases that publish a sysupgrade image for the exact profile, classifies each move (upgrade, downgrade, reinstall, channel switch), explains migration risks (downgrades are never presented as safe; the default for downgrades is *not* to keep settings), runs a preflight (board, profile, image type, checksum, flash size, wired connection, backup) and asks for explicit confirmation. Requires SSH key login to the router for the upload and for `sysupgrade`.

## Backup & Restore
See `backup-and-recovery.md`.

## Network Tools
Live ping with latency graph, loss and jitter; port checks; DNS; ARP neighbours; adapter and subnet information; SSH and LuCI tests; reachability. Probing is limited to private LAN addresses.

## Settings
Appearance and six themes with a live contrast-checked preview, language, animations and reduced motion, network adapter preference, router user name, download/backup folders, database synchronisation interval, notifications, updates, diagnostics, reset. Settings persist across restarts.


## Notes carried over from 3.5.0
- **Saved Routers** keep address, ports, user and an SSH key path; passwords are protected by Windows. Use *Connect* to make a router active; the Dashboard and header then show what the connection test actually observed.
- **Install Wizard** shows 7 chips for the 14 steps and a safety summary (✔ confirmed, ✖ failed, ○ not known yet). *Cancel* works until just before `sysupgrade` starts; after that the router is flashing and must not be interrupted.
- **Recovery Center** offers TFTP only for a verified profile that documents it, with a verified image and the required PC address configured.
- SSH password login is not supported; use SSH keys.


## New in 3.6.0

- **Operation Center** (sidebar > Application): every download, backup, restore, scan, flash and install is listed with state and progress. Only tasks that can be stopped safely have a working Cancel; flashing cannot be cancelled once started. A task that was running when the application closed is shown as *Interrupted*, never as running.
- **Saved routers**: group, tags, notes and a per-router network timeout; search and filter by group or tag.
- **Router Information > Router health**: start/stop monitoring (refresh 5 s or more). Metrics the router does not provide show *unavailable*. Storage and temperature need permission to run `df`/read the thermal file over ubus; many routers deny this.
- **Terminal** (sidebar > Router): see the Security guide. Needs an SSH key in the router profile and an approved host key.
- **Network Topology**: built from this computer's adapters/neighbour table (Windows PowerShell queries) and, if available, the router's DHCP leases and WAN state. Manually added entries are labelled *Manual*. It does not scan.
- **Diagnostic report** (Logs page): preview, then save. Choose a new file name; existing files are never overwritten.
- **Firmware Center > Local firmware library**: lists files in the download folder with SHA-256 and duplicate detection. A file is never called compatible because of its name.
- **Device database**: compatibility state (Verified / Partially verified / Unverified / Unsupported / Unknown), last verification date and source references are shown on the device panel.

### Added later in 3.6.0
- **Dashboard labels.** Every tile says where its information comes from: *Live* (measured in this session, with its age), *Measured earlier this session* (older than 10 minutes), *Cached from an earlier session* (remembered saved-router data, shown when nothing is connected), *Local record*, or *Unavailable*. Cached data is never presented as live.
- **Settings search** (top of Settings) hides sections that do not match; the header shows a running-task indicator that opens the Operation Center.
- **Network Tools > Diagnostics**: traceroute, HTTP/HTTPS test (HTTPS certificates are fully verified; a router's self-signed certificate is reported as *not trusted*, not silently accepted) and a subnet calculator. They run only when you press the button.
- **Device Database filters**: compatibility state, image type and target. The detail pane shows the state, last verification date, sources and whether a recovery method is documented. A recovery method is only *usable* for verified profiles.
