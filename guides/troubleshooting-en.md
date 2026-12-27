# All errors and fixes

[বাংলা](troubleshooting-bn.md) · [All routers](README.md)

Press **Ctrl+F** and search for part of the message. `…` stands for a variable value.

## Check these first

| Problem | Fix |
|---|---|
| Download failed / internet problem | Press Download again when online. If the PC IP is fixed, set it to automatic first. |
| Checksum or image structure mismatch | Do not use the file. Check model and version and download again. |
| Wrong model | Stop. Pick the model on the sticker. Never force. |
| No adapter / IP does not change | Keep the cable in and the router on; click Yes when Windows asks. |
| TFTP will not start / router never asks | Check PC IP and file name, close other TFTP apps, allow this app in the firewall, repeat the Reset timing. |
| Router page does not open | Type the address with http://, try another browser or a private window. |
| Stock page rejects the file (e.g. error 18005) | Stop. Do not force another file; check version and stock firmware. |
| OpenWrt does not answer | Wait 5 minutes, PC IP automatic, replug, open http://192.168.1.1. Otherwise use Recovery below. |
| SSH: REMOTE HOST IDENTIFICATION HAS CHANGED | If you just flashed it, press 'Forget old SSH key' on the Guide page. |
| sysupgrade -T fails | The file is damaged or not for this router. Do not flash. |

## If it does not connect

- Check the cable is in a LAN port (not WAN); try another cable or port.
- Turn off Wi-Fi and VPN. In Win+R → ncpa.cpl check Ethernet is enabled.
- Press Check status: the app tests the link to the IP in the step itself (no CMD needed).
- Power off, wait 10 s, power on and wait 2-3 minutes. (Never during a flash.)

## Flashing and pre-flight checks

**What to do:** Nothing has been written when a check refuses. Fix the named cause (right image and model, fresh backup, stable wired link, enough free RAM: reboot the router), then retry. Never force.

| Error message |
|---|
| only root is supported |
| cannot read board info: … |
| cannot verify router free RAM (/proc/meminfo unavailable); nothing was flashed |
| cannot verify free space on /tmp (df -k /tmp unavailable); nothing was flashed |
| insufficient free RAM (… MB free, need at least … MB); nothing was flashed |
| insufficient space on /tmp (… MB free, need at least … MB); nothing was flashed |
| backup belongs to profile '…', not '…' |
| backup hardware revision '…' does not match '…' |
| backup manifest has no board_name; cannot confirm it matches this router |
| backup board '…' does not match router board '…' |
| backup MAC address does not match this router |
| upload failed: … |
| the uploaded file could not be verified on the router (sha256sum unavailable or failed); nothing was flashed |
| the file on the router differs from the verified image (corrupted upload); nothing was flashed |
| device rejected image: … |
| sysupgrade failed to start: … |
| backup is missing critical partition '…' |
| explicit confirmation is required |
| only sysupgrade images may be used on an installed OpenWrt router |
| Wi-Fi flashing requires Keep settings ON so wireless access returns after reboot |
| device board does not match the selected profile |
| cancelled before flashing started |
| live router board '…' does not match expected '…' |
| backup does not match this router: … |
| could not re-read board from router before flashing: … |
| router resource check failed: … |

## Serial and RAM-boot recovery

**What to do:** Check the exact device id and revision, use the initramfs image for this model, check TX/RX/GND (3.3 V, no VCC) and baud rate. If the board name differs, do not flash.

| Error message |
|---|
| the router did not report available RAM; nothing was flashed |
| not enough free RAM (… MB for a … MB image); nothing was flashed |
| not enough space on /tmp; nothing was flashed |
| the router did not confirm an identical copy (SHA-256); nothing was flashed |
| the router rejected this image; nothing was flashed |
| this image cannot keep settings; nothing was flashed |
| sysupgrade was refused: … |
| enter the exact OpenWrt device id, for example tplink_archer-c7-v2 |
| enter the hardware revision printed on the router label |
| revision '…' does not match device id '…' |
| image file not found |
| this is not an initramfs image for '…' (sysupgrade and factory images are refused) |
| not a uImage or FIT file; use the guided steps for this device |
| image is empty or larger than 64 MB |
| image (… MB) does not fit safely at 0x… in … MB RAM |
| command not allowed: … |
| this bootloader is not a recognised U-Boot; use the guided steps |
| unknown transfer method |
| bad address |
| booted system reports board '…', not '…'. Do NOT flash; power-cycle the router |
| no expected answer on the serial console |
| RAM size unknown (no bdinfo); enter the router's RAM in MB |
| TFTP transfer failed or size differs |
| this U-Boot cannot verify the loaded data; not booting |
| data in RAM differs from the file; not booting |
| enter the exact device id and the hardware revision from the label |
| only the official squashfs-sysupgrade image for '…' can be written |
| this image type cannot be raw-written (NAND/tar images need sysupgrade) |
| router command failed: … |

## Raw partition writing

**What to do:** If mtd reported an error or the link dropped during a write, do NOT reboot or power off; wait 5 minutes and read the official page. Otherwise use sysupgrade and a backup of this same router.

| Error message |
|---|
| router reports board '…', not '…' |
| this router has no single 'firmware' partition; use sysupgrade instead |
| image is larger than the firmware partition |
| no ART/factory partition found to prove the backup belongs to this router |
| uploaded file differs from the image |
| mtd reported an error; do not reboot, retry or restore: … |
| the router could not download the image (allow this program in the firewall) |
| telnet cannot make a backup; choose a complete backup folder of this router |
| backup of '…' is not from this router |
| connection lost during the write: the result is unknown. Do not power off for 5 minutes |
| image is empty or larger than 128 MB |
| the computer and the router need different addresses |

## nmrpflash and TFTP

**What to do:** Install Npcap, pick the correct adapter, press the app button before powering the router, allow the app in Windows Firewall.

| Error message |
|---|
| choose the nmrpflash program first |
| cancelled; check the router before trying again |
| nmrpflash failed (…): … |
| enter the interface name shown by 'List interfaces' (for example net0) |
| no answer from the router (is its recovery TFTP server running?) |
| cancelled; the router may hold an incomplete file |

## SSH connection and commands

**What to do:** Install Windows OpenSSH Client, confirm SSH is enabled on the router, check the key path and IP, wait 1 minute after a reboot and retry.

| Error message |
|---|
| cannot load SSH key …: … |
| Key for …:… is not trusted. |
| empty ssh/scp command |
| unsupported program for paramiko backend: … |
| scp command missing source or destination |
| scp destination missing remote path |
| paramiko_run_to_file only supports ssh |
| paramiko_run_cancellable only supports ssh |
| ssh error: … |
| ssh connect failed: … |
| ssh command missing target or remote command |
| timeout after …s: … |
| ssh stream failed: … |
| ssh command failed: … |

## Router login and saved routers

**What to do:** Use a private LAN address (e.g. 192.168.1.1), check username and password, and turn off VPN. For a certificate or fingerprint mismatch continue only if you reflashed or reset the router yourself.

| Error message |
|---|
| only IPv4 LAN addresses are supported |
| response is not a `system board` result |
| certificate fingerprint does not match the pinned value |
| cannot read the certificate from …:… (…) |
| port out of range |
| ubus error: … |
| malformed ubus result |
| login failed |
| cannot reach …:… (…) |
| router did not return JSON-RPC (is this LuCI/uhttpd?) |
| host must be an IPv4 address or a host name |
| is not a private LAN address; this application only talks to routers on your local network |
| ssh_auth must be key or none |
| tls_pin must be a SHA-256 fingerprint |
| invalid user name |
| group must be text of at most 40 characters |
| timeout must be 0 (default) or 2-120 seconds |
| duplicate router id |
| a router with this name already exists |
| unknown router |
| '…' did not resolve to an IPv4 address |

## Backup files

**What to do:** Use the right password (8+ characters) and an undamaged backup made by this app. Existing backups are never overwritten; choose a new name.

| Error message |
|---|
| not a router backup file |
| cannot change field: … |
| '…' could not be resolved: … |
| an empty password is not allowed |
| the backup password must be at least … characters |
| not an encrypted backup file |
| already exists; refusing to overwrite a backup file |
| archive is empty or exceeds the allowed size |
| keep_last must be at least 1 |
| wrong password, or the file was modified or damaged |
| this backup is encrypted; a password is required |
| not a valid backup archive |
| unexpected folder in archive |
| unsafe name in archive: … |

## App updates

**What to do:** Do not run the downloaded file. Download the installer manually from the GitHub release page and check SHA256SUMS.txt.

| Error message |
|---|
| update repository not configured |
| the update manifest is malformed |
| update URL is not an official GitHub Release asset |
| bad sha256 |
| signature check returned an unexpected result |
| signature check failed: … |
| installer not trusted: … |
| the update manifest is not valid JSON |
| manifest missing … |
| the update manifest has an invalid size or version |
| signature check returned unreadable output |
| installer integrity: … |

## Flash chip dump checks

**What to do:** Check clip, wiring and power, enter the real chip size, read the chip twice into two separate files.

| Error message |
|---|
| enter the router model and hardware revision |
| enter the flash chip size in MB (1, 2, 4 ... 128), read from the chip's datasheet |
| choose at least two separate reads of the chip |
| dump file not found |
| the same file was chosen twice; read the chip again |
| every dump must be exactly … MB |
| the reads differ: check the clip, wiring and power, then read again |
| the dump is blank; the chip was not read |
| both halves are identical: the chip is probably smaller than the size entered |
| the backup has no ART/factory partition to compare |
| partition '…' from the backup is blank or not in this dump |

## Profile data and files

**What to do:** Reinstall the app or sync the database again. Do not edit data files by hand.

| Error message |
|---|
| detection profiles must be a non-empty JSON list |
| forbidden executable field: … |
| hardware list must be a JSON object with non-empty fields and rows |
| duplicate profile id: … |
| downloaded payload must be bytes |
| written file verification failed |
| bad checksum file |

## Keys, serial transfer and manifests

**What to do:** For keys choose a new name or a valid key file. For XMODEM check cable and baud rate and restart the transfer. For missing files make the backup again.

| Error message |
|---|
| a key named … already exists; it will not be overwritten |
| the .pub file does not contain a recognised public key |
| not a single valid public key line |
| key generation failed: … |
| no public key found next to the private key (…) |
| ssh-keygen could not run: … |
| could not restrict permissions on the private key: … |
| XMODEM payload exceeds 128 bytes |
| EOT not acknowledged by receiver |
| timed out waiting for receiver ('C' or NAK) |
| packet … not acknowledged after … retries |
| transfer aborted by receiver |
| unsupported or empty manifest |
| missing backup file: … |
| empty backup file: … |
| manifest unreadable: … |
| missing file: … |
| bad checksum field: … |
| unsafe component: … |

## PC network settings and host keys

**What to do:** Run the app as administrator, choose the Ethernet adapter, or set the IP by hand in ncpa.cpl. Check SSH is enabled.

| Error message |
|---|
| adapter name contains unsupported characters |
| invalid prefix length: … (expected 8-30) |
| explicit user confirmation is required before changing adapter IP settings |
| failed to apply static IP (exit=…) |
| gateway address cannot equal the PC static address |
| gateway … is outside subnet … |
| invalid gateway address: … |
| malformed key |
| the router did not present an SSH host key (is SSH enabled?) |
| bad port |
| paramiko is required to scan SSH host keys |
| receiver did not start the data phase |
| receiver did not finish the batch |

## Terminal, stock SSH and restore

**What to do:** Set up SSH key login and approve the host key. Run one command at a time. Wait for any running operation to finish.

| Error message |
|---|
| The terminal needs SSH key authentication (set a key in the router profile). |
| SSH key file not found; check the key path in the router profile. |
| empty command |
| commands must be a single line of at most 2000 characters |
| The SSH host key of … has not been approved yet. |
| The router's SSH host key changed or does not match the approved key. Do not continue unless you changed the router/firmware; re-verify the fingerprint. |
| not a complete stock SSH database |
| bad database version |
| record lacks brand, model or status |
| unsafe command in … … |
| commands without a source |
| cannot read /proc/mtd: … |
| device reported no MTD partitions; a raw flash backup is not possible here |
| nothing could be backed up |
| restore needs explicit confirmation |
| the router could not read the uploaded archive; nothing was changed |
| restore failed: … |
| export content differs from what was previewed |
| not a final state: … |
| Router '…' already has an active operation: … |
| settings file must contain a JSON object |

## Database, drivers and network tools

**What to do:** Check internet, sync again, keep the old database. For drivers choose a dedicated folder containing .inf files. Network scans work only on your LAN.

| Error message |
|---|
| version.json not found |
| invalid version: … |
| profile file is too large |
| profile file must contain a profile or a list of profiles |
| hardware list is incomplete |
| profile database must be a JSON list |
| refusing to install an empty database |
| no previous database version to roll back to |
| already at oldest retained version |
| previous version is damaged: … |
| copy verification failed |
| is not in a private LAN range; the sweep only runs on your local network |
| unsupported prefix length |
| unsupported driver action: … |
| folder name contains quotes or unsafe characters |
| choose a dedicated subfolder rather than a bare drive root |
| driver folder does not exist: … |
| no .inf driver files found in: … |
| not a `ubus call system board` result |
| network query failed: … |
| OUI list looks truncated (… entries); not installed |
| private LAN addresses only |
| bad range |
| range too large |
| the version list is not a JSON object |
| untrusted source: … |
| response too large |

## Downloads and firmware files

**What to do:** Delete the bad file and download again with a stable connection. Never use a file that fails size or checksum.

| Error message |
|---|
| download paused |
| expected checksum missing or malformed |
| file not found: … |
| size mismatch: … != … |
| not a regular file |
| file is outside the firmware library |
| not a profiles.json document: … |
| missing or malformed sha256 |
| malformed image entry |
| file is empty or larger than the allowed firmware size |
| this method has no documented upload file name |
| image does not fit this router or method |
| unsupported read |
| unsupported ubus call |

## Addresses and helper programs

**What to do:** Correct the address format. For a checksum failure on nmrpflash or an image, do not use the file; download again.

| Error message |
|---|
| '…' is not a valid host name or IP address |
| IPv4 address and a prefix of 0-32 are required |
| traceroute could not run: … |
| use the form 192.168.1.10/24 or '192.168.1.10 255.255.255.0' |
| is outside the local network; probing is limited to private LAN addresses |
| at most … ports per check |
| resolver returned no result |
| this file differs from the official OpenWrt checksum; it is damaged or altered |
| the downloaded nmrpflash does not match the expected checksum; not used |
| nmrpflash.exe does not match the expected checksum; not used |
| cannot download nmrpflash (is the internet connected?): … |

## Windows, security and other

**What to do:** Use the same Windows user that saved the password, keep the app in a normal folder, reconnect the cable. If it repeats, export diagnostics from Logs and open a GitHub issue.

| Error message |
|---|
| DPAPI is only available on Windows |
| the credential file could not be read and could not be set aside; refusing to overwrite it |
| invalid credential key |
| empty secret |
| stored credential could not be decrypted (different Windows user or damaged data) |
| unsafe file name: … |
| reserved file name: … |
| path escapes base directory: … |
| args must be a non-empty list of strings |
| program not allow-listed: … |
| cannot execute …: … |
| receiver reported an error |
| connection closed by the router |
| session ended |
| no stable version published |
| no staged update for this version |
| the staged installer file is missing |
| snapshot has no executable |
| no staged update found |
| bad capability level: … |
| a reason is required unless supported |
| vendor key already built in: … |
| invalid key or name |
