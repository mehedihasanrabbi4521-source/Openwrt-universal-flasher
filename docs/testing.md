# Testing

`python -m unittest discover -s tests -t .` (2.0.0 baseline: 186 tests, 4 skipped. 3.5.0 in the sandbox: 291 tests, 5 skipped; the skipped ones need real PySide6 or Windows and run only in CI). Network and router interactions use mocked HTTP/JSON-RPC servers, fake SSH runners and local sockets, so no router is needed. UI logic runs against `tests/qt_stub.py`, which does not validate Qt API use or rendering; `tests/test_ui.py` and `tests/test_ui_lifecycle.py` use real Qt when installed. `scripts/static_check.py` and `scripts/scope_check.py` find undefined names. Hardware-dependent checks are listed in `hardware-test-checklist.md` and have not been executed. Current results and their limits: `TEST_RESULTS.md`.


## 3.6.0

Command (also what CI runs): `python -W error::ResourceWarning -m unittest discover -s tests -t .` - ResourceWarnings are treated as errors, so any leaked socket, file or temp directory fails the suite.

Three kinds of UI test exist, and only one of them proves the real interface:

| Kind | Files | Meaning |
|---|---|---|
| Qt stand-in | `test_ui_smoke`, `test_ui_lifecycle` (part 1), `test_v36_ui_ops`, `test_v36_ui_tools`, `test_v3_ui_logic` | Logic and wiring against `tests/qt_stub.py`. Skipped when real PySide6 is installed (`tests/qt_guard.py`). **Not** a rendering or real-Qt test. |
| Real PySide6 (offscreen) | `test_ui.py`, `test_ui_lifecycle` (part 2), `test_ui_v36_real.py` | Builds every page for all six themes, renders each page to an image, checks for leaked translation keys, RTL switching, worker end-to-end with the Operation Center, Dashboard provenance labels. Skipped without PySide6. **Written but not yet executed in the development sandbox**; the CI jobs `qt-linux` and the Windows job are where they run. |
| Real Windows | `test_v3_connection.CredentialTests` (DPAPI), installer install/launch/uninstall in `build-windows.yml` | Only meaningful on a Windows runner. |

Other 3.6.0 guards: parser fuzz (`test_v36_parser_fuzz`, malformed external data must fail with the parser's own error type), JSON/SQLite corruption tolerance (`test_v36_safeio`), strict SSH host keys (`test_v36_terminal_session`), device-profile trust rules (`test_v36_device_states`), localization honesty and a staleness check of `docs/localization-status.md` (`test_v36_localization`), release tool gate (`test_v36_release_tool`). Simulated routers are used in controlled tests and are never evidence of hardware validation.

Static checks: `ruff check .` (rules E9, F63, F7, F82, F811), `scripts/static_check.py`, `scripts/scope_check.py`, `pip-audit -r requirements.txt`. In the development sandbox only `static_check.py`, `scope_check.py` and an approximation of F811 could be run; Ruff and pip-audit run in CI.
