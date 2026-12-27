# 7.0.8 report (Phase 5: UI and final QA)

## Cause of the black checkmarks
No theme styled indicator sub-controls or set a QPalette, so Qt used the operating system's colours.

## Fixed
- `app/themes/controls.py`: indicator, arrow, header and progress rules; theme palette; Fusion style.
- `scripts/make_theme_assets.py` -> `resources/themes/` (rerun after changing theme colours).
- `app/ui/shell.py`: the selected sidebar icon uses the text colour.
- `app/ui/polish.py`: the embedded Terminal is no longer treated as a pop-up (this hid its input box).
- Terminal quick actions use 3 columns; address box is wider.
- Fixed colours removed from the easy wizard and wiring diagram.

## Verified
- Offscreen (Linux, real PySide6): control gallery in all six themes; every page in all six themes (empty state, 1200 px); selected dialogs;
  no page scrolls sideways at 900 and 1200 px width; contrast tests in `tests/test_v708.py`.
- Test totals: see TEST_RESULTS.md.

## Not verified
- Windows 10/11 build, installer and on-screen look: run the GitHub workflow and check on your PCs.
- No real router: connection, login, SSH and flashing remain simulated.
- Pages with real router data and most pop-up dialogs were not viewed in every theme.

## Manual-command wording
- Wizard help, Terminal guide and model guides now point to the app's Router Detection / Wiring instead of ipconfig.
- Kept on purpose: the optional `ssh-keygen` entry (marked Windows CMD only) and the by-hand IP commands in the model sheet.
