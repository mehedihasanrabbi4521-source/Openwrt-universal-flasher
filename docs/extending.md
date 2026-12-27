# Extending
**Language:** add `{code,name,direction}` to `resources/translations/languages.json`, create `<code>.json` with keys from `en.json` (placeholders must match). Status is computed from real coverage, never declared; reviewers should only treat a language as reviewed after native-speaker review.
**Theme:** add a token dict to `app/themes/palettes.py`, add its id to `THEMES` in `app/core/settings.py`; `validate_theme` enforces contrast.
**Install method:** add the executor under `app/flashing/`, gate it through `decide()` and `preflight()`, add tests, and only then mark profiles `automated` after hardware testing.
