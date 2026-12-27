# 7.0.4 report (Phase 1: router connection)

- Selecting a brand now finds the answering address (brand IPs, then LAN/Wi-Fi gateways).
- Imou default address is 192.168.10.1; HX21 SSH retries with longer timeouts and clearer errors.
- In-app login: brand login pages (ASUS, Xiaomi, MikroTik, OpenWrt), vendor host-name redirects, password-only and framed forms.
- Connection test: LuCI 403 login page recognised, one retry on timeout, reachable non-OpenWrt routers no longer reported unreachable.
- Not verified on real hardware.

Test on Windows: brand selection on LAN and Wi-Fi; ASUS and Imou in-app login; HX21 status check.
