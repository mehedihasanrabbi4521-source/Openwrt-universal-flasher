# 7.0.7 report (Phase 4: flashing reliability)

- Fixed a false failure when the router closed SSH while starting sysupgrade (no exit status).
- After reconnect, firmware reading is retried for 3 minutes while first boot finishes.
- A dropped LuCI reply during reboot is no longer an error.
- Classic wizard: a slow first boot says "wait and check again" instead of failing. HX21 waits up to 10 minutes.
- Install page shows Upload, Flashing, Reboot, Reconnect and Verify separately.
- Mi Router 4C upgrade/downgrade scenarios are simulated tests only; no hardware test.

