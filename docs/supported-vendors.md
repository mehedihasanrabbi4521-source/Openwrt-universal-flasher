# Supported vendors (3.6.0)

Every router has ten **independent** capability levels (`detected`, `identified`, `login_supported`, `read_only_management`, `firmware_catalogue`, `backup`, `upgrade`, `stock_installation`, `recovery`, `hardware_verified`). The Router Information page shows each with its reason. A vendor appearing in the list is not a claim that its routers are manageable.

| Vendor class | Detected | Identified | Login | Management | Flashing |
|---|---|---|---|---|---|
| OpenWrt (LuCI/ubus) | yes | yes, from the board name after login | yes (ubus session) | read-only | only with a verified, hardware-tested profile and SSH key authentication |
| Generic Linux router | reachability only | no | SSH key only | no | no |
| TP-Link, Xiaomi, Redmi, Huawei, ZTE, Tenda, ASUS, D-Link, NETGEAR, Mercusys, MikroTik, Ubiquiti, Linksys, GL.iNet, Cudy, TOTOLINK, Ruijie/Reyee, Zyxel, Nokia, FiberHome, Technicolor, Arris, Cisco, H3C (stock firmware) | MAC-prefix **hint** only | never from a MAC; choose the model by hand | **not implemented** (login protocols are model-specific; no vendor API is assumed) | no | only if a verified profile documents a method; none ship verified |
| ISP-provided / operator-managed | hint only | no | no | no | no (often locked) |
| Other vendors | via data-only JSON plugins in `vendor_plugins/` (name + MAC keywords) with the same hint-only behaviour | | | | |

Verification status of every shipped profile: **unverified** (no hardware test has been performed by this project). See `docs/hardware-test-checklist.md`.
