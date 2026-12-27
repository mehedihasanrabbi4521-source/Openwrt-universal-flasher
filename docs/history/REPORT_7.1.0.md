# 7.1.0 report

## Fixed
- Saved web login: the router's own page runs in the app; after login the password is stored with Windows DPAPI and the router appears in Saved routers. Connect fills it and presses Login once. Model/firmware are saved when the page shows them.
- Address names (asusrouter.com, imouwifi.net, miwifi.com ...) are accepted in the address box.
- Upgrade: an error from the closing link is judged by whether the router really rebooted.
- SSH: plain explanation of failures; the Connect button can accept a new host key.
- Checkbox outlines are high-contrast on all themes. Easy install has a connection-check button.

## Limits
- Stock firmware without an SSH server cannot be given SSH by the app; use the web login.
- Web login detection relies on the password box disappearing. If it does not, press "I am logged in - save". Pages that encrypt or replace the box may not auto-fill on reconnect.
- Wizard step texts were not rewritten; only steps the app could already act on, plus the connection check.
- After a flash without keeping settings, the new SSH key must be accepted before the version can be verified.

## Tests
- Test modules run one by one (Linux, offscreen) pass; lint and the four check scripts pass.
- Web login, save and one-click reconnect: tested in the real embedded browser against a fake router page only.
- Not tested: Windows, real routers (including Imou and Mi 4C), GitHub Actions, pip-audit.
