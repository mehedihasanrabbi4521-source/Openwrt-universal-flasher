# Router compatibility

The app ships **no curated verified device profiles**. Everything in the generated database is `unverified`: the firmware metadata is official, but the installation procedure has not been validated on hardware by this project.

| Router state | What the app can do |
|---|---|
| Already OpenWrt, board reported by the router | Identify by board name; upgrade/downgrade/reinstall via sysupgrade after preflight (SSH key required). Not hardware-tested. |
| Stock firmware | Manual selection, official image lookup and download, **guided** installation using the official page for that device. Automation only if a verified profile declares a method. |
| Unknown | Manual selection only. |

Hardware revisions matter: images for `v1` and `v2` of the same model are different. If the database holds several revisions the app makes you choose; it never guesses.

Recovery (TFTP) is offered only for profiles that contain a `recovery` block; the app does not assume any router supports it.

To add a verified profile see `device-profiles.md` and `hardware-test-checklist.md`.
