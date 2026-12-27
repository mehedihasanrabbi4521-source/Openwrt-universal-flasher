# Architecture 3.5.0
Same layers as 3.0.0 (`ARCHITECTURE_3.0.0.md`). Additions: `app/recovery/eligibility.py` (pure gate for recovery), `app/flashing/summary.py` (step/safety model), `FlashCancelled` in the orchestrator, release scripts (`make_version_info.py`, `validate_release.py`) and `build-onefile.spec`. Rule kept: logic modules import no Qt; UI pages call them.
