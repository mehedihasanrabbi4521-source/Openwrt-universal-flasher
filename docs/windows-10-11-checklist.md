# Windows 10 / 11 checklist

Run on a clean PC, once on Windows 10 (1809 or later) and once on Windows 11. Mark a box only after doing it.

| # | Check | Win 10 | Win 11 |
|---|---|---|---|
| 1 | Setup installs; the app starts; uninstall removes it and keeps user data | [ ] | [ ] |
| 2 | Signature: file Properties > Digital Signatures shows your name (Setup, app) | [ ] | [ ] |
| 3 | English on first start; Bangla after selecting it; no mixed text | [ ] | [ ] |
| 4 | 100%, 125% and 150% display scaling: no clipped text | [ ] | [ ] |
| 5 | Standard user: the administrator prompt appears when the PC address is changed; Cancel is handled | [ ] | [ ] |
| 6 | PC address is restored after install, and offered again after a forced close | [ ] | [ ] |
| 7 | Firewall prompt for TFTP handled; a blocked firewall is explained | [ ] | [ ] |
| 8 | USB serial adapter driver is detected | [ ] | [ ] |
| 9 | Support report contains no password, Wi-Fi name or public address | [ ] | [ ] |
| 10 | Offline pack saved on one PC loads on a second PC without internet | [ ] | [ ] |
| 11 | One install per method you can test: only one highlighted button, moving bar while a job runs | [ ] | [ ] |
| 12 | Router reboot during install: "Please wait" shows, the app reconnects (also after an IP change) and no false "task failed" | [ ] | [ ] |
| 13 | Close the app (and restart the PC) mid-install: it resumes and checks the router before any second write | [ ] | [ ] |
| 14 | Unplug the cable or internet: a plain message in the chosen language | [ ] | [ ] |
| 15 | 1366x768 at 150%: the Terminal section scrolls and nothing overlaps | [ ] | [ ] |
| 16 | Before each write: the summary shows model, revision, SHA-256 and recovery route | [ ] | [ ] |

## Signed installer
The `build-windows` workflow signs only when the repository secrets `WINDOWS_CERT_PFX_BASE64` and `WINDOWS_CERT_PASSWORD` exist.
Without your own code-signing certificate the build is unsigned. See `signing-and-release-setup.md` and
https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool

## Marking a router as tested
After a real install is confirmed, add it to `resources/hardware_tested.json`:

    "models": {"<profile id>": {"date": "YYYY-MM-DD", "version": "7.7.8", "tester": "name", "evidence": "link or log file"}}
