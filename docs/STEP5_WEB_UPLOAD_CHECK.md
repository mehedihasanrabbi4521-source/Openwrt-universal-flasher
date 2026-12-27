# Step 5: General web-upload guide checks

Not verified on hardware. হার্ডওয়্যারে পরীক্ষা করা হয়নি।

## Batch 1 (6.0.1) — 10 models + GL-MT6000

49 of 59 general web-upload guides remain.

| Model | Result | Easy one-button web | Source |
|---|---|---|---|
| `asus-rt-ax54` | Changed: NOT web upload. Official wiki says stock web/ASUS tool unsupported; use SSH `mtd-write` (or serial + TFTP). Profile is v1 (`ramips/mt7621`). | No (manual) | https://openwrt.org/toh/asus/rt-ax54 |
| `linksys-e7350` | Changed: dual-boot (`firmware` / `alt_firmware`). Must install Linksys OEM firmware first so router runs from `alt_firmware`, then flash OpenWrt factory via web GUI. | No (manual, 2 uploads) | https://openwrt.org/toh/linksys/e7350 |
| `cetron-ct3003` | Updated: rename `squashfs-factory.bin` to `factory.bin`, upload via web UI, then Restore inside OpenWrt. | Yes (`factory.bin`) | https://lists.infradead.org/pipermail/lede-commits/2023-September/019303.html |
| `comfast-cf-e393ax` | Changed: NOT web upload. Custom OpenWrt stock (`192.168.10.1`); edit config backup to clear root hash, upload config for SSH, `sysupgrade -n -F` factory then sysupgrade. | No (manual) | https://lists.infradead.org/pipermail/lede-commits/2024-July/021717.html |
| `iptime-ax3000m` | Changed: NOT web upload. Hold Reset >10 s, use `ipTIME Firmware Wizard(11ac)` or TFTP put to `192.168.0.1` as `ipTIME_FIRM_WARE` (PC `192.168.0.100/24`). A/B slot B warning added. | No (manual; `tftp_put` does not override remote name yet) | https://openwrt.org/toh/iptime/ax3000m |
| `iptime-ax3000sm` | Changed: NOT web upload. Hold Reset >10 s, use `ipTIME Firmware Wizard(11ac)` or TFTP put to `192.168.0.1` as `ipTIME_FIRM_WARE` (PC `192.168.0.100/24`). | No (manual; `tftp_put` does not override remote name yet) | https://openwrt.org/toh/iptime/ax3000sm |
| `elecom-wrc-x3000gs3` | Updated: router mode, `http://192.168.2.1/`, `ファームウェア更新` -> `適用`, wait ~120 s. Added model-variant warning. | Yes (`192.168.2.1`) | https://lists.infradead.org/pipermail/lede-commits/2025-July/026368.html |
| `acelink-ew-7886cax` | **Not found**: no wiki device page; OpenWrt points to commit `07765f28b791`, which could not be read here. Removed generic upload step. | No (manual) | https://openwrt.org/docs/guide-user/installation/installation_methods/see_git-commit |
| `buffalo-bhr-4grv` | **Not found**: no official OpenWrt device page or commit found. Stock IP is `192.168.12.1` (Buffalo FAQ); third-party notes describe TFTP + `accept_open_rt_fmt=1`, not web upload. | No (manual) | https://www.buffalo.jp/support/faq/detail/166.html |
| `buffalo-wzr-450hp2` | Confirmed: web upgrade from stock Buffalo branded DD-WRT with `squashfs-factory.bin` (serial+TFTP initramfs alternative noted). | Yes | https://openwrt.org/toh/buffalo/wzr-450hp2 / https://lists.infradead.org/pipermail/lede-commits/2024-December/023757.html |
| `glinet-gl-mt6000` (open note) | Confirmed: flash `sysupgrade` image from GL.iNet web UI (`http://192.168.8.1`), Do not keep configuration; factory image may brick. Added to `STOCK_ACCEPTS_SYSUPGRADE`. | Yes (`192.168.8.1`) | https://openwrt.org/toh/gl.inet/gl-mt6000 |

## Batch 2 (6.0.2) — 20 models (11–30)

29 of 59 general web-upload guides remain.

| Model | Result | Easy one-button web | Source |
|---|---|---|---|
| `buffalo-wzr-600dhp` | Changed: international units use WZR-HP-AG300H OEM web upgrade (`http://192.168.11.1`) or TFTP recovery (`02:aa:bb:cc:dd:20`, PC `192.168.11.2`, 4 s window); Japanese units require hidden debug page (`bufpy` / `otdpopy+<pw>`), `accept_open_rt_fmt 1` and intermediate DD-WRT first. | No (manual, region/DD-WRT flow) | https://openwrt.org/toh/buffalo/wzr-600dhp / https://openwrt.org/toh/buffalo/wzr-hp-ag300h |
| `buffalo-wzr-hp-ag300h` | Updated: OEM web upgrade at `http://192.168.11.1` (`Administration -> Firmware Upgrade`) with factory image; DD-WRT/region warning and TFTP recovery note (`02:aa:bb:cc:dd:20`, PC `192.168.11.2`, 4 s window). | Yes (`192.168.11.1`) | https://openwrt.org/toh/buffalo/wzr-hp-ag300h |
| `buffalo-wzr-hp-g302h-a1a0` | **Partial / commit unreadable**: Japanese variant of WZR-HP-G300NH2 / WZR-300HP (64 MB RAM low-resource warning). Techdata says `GUI OEM, see git-commit` (`6d1abbcab482556ad13cc7285680b97d4a28a465`, unreadable here); wiki notes locked U-Boot v1.08 and TFTP (`02:AA:BB:CC:DD:1A`) needing `accept_open_rt_fmt=1`. | No (manual) | https://openwrt.org/toh/hwdata/buffalo/buffalo_wzr-hp-g302h_a1a0 / https://openwrt.org/toh/buffalo/wzr-hp-g300nh2 |
| `buffalo-wzr-hp-g450h` | Changed: NOT web upload on official wiki. Documents TFTP recovery (PC `192.168.11.2`, static ARP `192.168.11.1` -> `02:aa:bb:cc:dd:23`, 4 s window; no renamed filename/window start listed), DD-WRT migration via SSH/Telnet (`mtd -r write`), and serial console recovery. | No (manual) | https://openwrt.org/toh/buffalo/wzr-hp-g450h |
| `belkin-f9j1108-v2` | **Not found / commit unreadable**: no wiki device page; techdata lists `GUI OEM, U-Boot web recovery` and commit `b9971db7c365c0145faf1db2e78ee48cee4b643d` (unreadable here). Removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/belkin/belkin_f9j1108_v2 / https://openwrt.org/docs/guide-user/installation/installation_methods/u-boot_web_recovery |
| `belkin-f9k1115-v2` | Confirmed: stock GUI upload of `factory.bin`. Added `F9K1119v1`/`v2` warning, WAN-input note, and recovery note (`Bootloader Upgrade UI`, `http://192.168.2.1`). | Yes | https://openwrt.org/toh/belkin/f9k1115v2 |
| `dlink-dir-825-c1` | Changed: wiki warns there is no working 24.10.1 factory image (install 23.05.5 first, then sysupgrade to 24.10.1), Ethernet port failure warning, and older-browser/C-tool requirement for recovery (`192.168.0.1`, PC `192.168.0.100/24`). | No (manual) | https://openwrt.org/toh/d-link/dir-825 |
| `dlink-dir-835-a1` | Updated: stock D-Link web upgrade at `http://192.168.0.1` with factory image; completion not obvious and power LED turns amber on OpenWrt. | Yes (`192.168.0.1`) | https://openwrt.org/toh/d-link/dir-835_a1 |
| `dlink-dir-842-c1` | Changed: **2 uploads required** (`factory.bin` then `sysupgrade.bin`, renamed). Do NOT power off between them or U-Boot enters failsafe due to checksum change. Unsupported Realtek A1/B1/R1 warning added. | No (manual, 2 uploads) | https://openwrt.org/toh/d-link/dir-842 |
| `dlink-dir-842-c2` | Changed: **2 uploads required** (`factory.bin` then `sysupgrade.bin`, renamed), same checksum warning as C1. C2 has 1x USB 2.0. | No (manual, 2 uploads) | https://openwrt.org/toh/d-link/dir-842 |
| `dlink-dir-842-c3` | Changed: **2 uploads required** (`factory.bin` then `sysupgrade.bin`, renamed); wiki notes stock firmware 3.14 (C3E) rejected normal OEM web upgrade and required U-Boot failsafe (`PC 192.168.0.2`, `http://192.168.0.1`) + SSH `sysupgrade -v`. | No (manual, 2 uploads + failsafe) | https://openwrt.org/toh/d-link/dir-842 |
| `iodata-wn-ac1167dgr` | **Not found on OpenWrt wiki**: no device page exists, so OpenWrt factory-image steps are unverified. Official I-O DATA manual confirms stock LAN IP `192.168.0.1` and `システム設定 -> ファームウェア` (~50 s wait) only. | No (manual) | https://firmware-selector.openwrt.org/?version=25.12.6&target=ath79%2Fgeneric&id=iodata_wn-ac1167dgr / https://www.iodata.jp/lib/manual/wn-ac1167dgr/ouyou/firm.htm |
| `iodata-wn-ac1600dgr` | Updated: `http://192.168.0.1/`, `ファームウェア` -> `更新`, wait ~150 s (same for DGR2/DGR3 per wiki). Serial+TFTP initramfs alternative noted. | Yes (`192.168.0.1`) | https://openwrt.org/toh/i-o_data/wn-ac1600dgr |
| `iodata-wn-ag300dgr` | **Not found on OpenWrt wiki**: no device page exists, so OpenWrt factory-image steps are unverified. Official I-O DATA manual confirms stock LAN IP `192.168.0.1` and `システム設定 -> ファームウェア` (~50 s wait) only. | No (manual) | https://firmware-selector.openwrt.org/?version=25.12.6&target=ath79%2Fgeneric&id=iodata_wn-ag300dgr / https://www.iodata.jp/lib/manual/wn-ag300dgr/ouyou/farm.htm |
| `tplink-tl-wr1043nd-v4` | Confirmed: OEM GUI factory upload (rename to short name e.g. `firmware.bin` if `"Please choose a file to upgrade"` repeats). TFTP recovery v4 (`wr1043ndv4_tp_recovery.bin`, PC `192.168.0.66`) noted. | Yes | https://openwrt.org/toh/tp-link/tl-wr1043nd / https://openwrt.org/toh/hwdata/tp-link/tp-link_tl-wr1043nd_v4 |
| `tplink-tl-wr842n-v3` | Updated: OEM GUI factory upload renamed to `firmware.bin` (`http://192.168.0.1`, `admin`/`admin` after reset/recovery). Added unsupported v4/v8/v9 warning and TFTP recovery v3 note (`wr842nv3_tp_recovery.bin`). | Yes (`192.168.0.1`, `firmware.bin`) | https://openwrt.org/toh/tp-link/tl-wr842nd / https://openwrt.org/toh/hwdata/tp-link/tp-link_tl-wr842n_v3 |
| `belkin-rt1800` | Changed: hardware-equivalent to `linksys-e7350` (dual-boot `firmware` / `alt_firmware`). Must flash OEM firmware first so router boots from `alt_firmware`, then flash OpenWrt factory via web GUI. | No (manual, 2 uploads) | https://openwrt.org/toh/linksys/e7350 / https://openwrt.org/toh/hwdata/belkin/belkin_rt1800_v1 |
| `dlink-dir-853-a3` | **Unverified / FIXME wiki**: wiki page still has an unedited Broadcom FIXME placeholder (`Upgrade.asp`); commit `6639623e75b8` unreadable here. NAND flash warning (vs A1/R1 SPI NOR) added. | No (manual) | https://openwrt.org/toh/d-link/dir-853_a3 / https://openwrt.org/toh/hwdata/d-link/d-link_dir-853_a3 |
| `jcg-q20` | **Not found / commit unreadable**: no wiki device page; techdata lists `GUI OEM` and points to commit `57cb387cfeee2a07902a2f1383ca471ef47265f3` (`9fa5b3a` / `lede-commits/2021-June/010867.html`, unreadable here). Removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/jcg/jcg_q20 / https://lists.infradead.org/pipermail/lede-commits/2021-June/010867.html |
| `tplink-archer-c2-v3` | Confirmed: normal factory image upload via stock web page, with wiki warning that modern browsers break login (use an older browser such as SeaMonkey). | Yes | https://openwrt.org/toh/tp-link/archer_c2_ac900 / https://openwrt.org/toh/hwdata/tp-link/tp-link_archer_c2_v3 |

One-button web-upload eligible count changed: `122` -> `109`. `tftp_flow` stays `{"tftp": 12, "put": 8}` and `ram_flow` stays `6`.

## Batch 3 (6.0.3) — 29 remaining models (31–59)

0 of 59 general web-upload guides remain.

| Model | Result | Easy one-button web | Source |
|---|---|---|---|
| `tplink-re450-v3` | Confirmed: OEM firmware web-gui upload of factory image (no TFTP recovery mode). Added 8/64 MB and unsupported v4 warnings. | Yes | https://openwrt.org/toh/tp-link/re450 |
| `tplink-archer-c5-v4` | Changed: NOT web upload on wiki; uses TFTP recovery (`tp_recovery.bin`, PC `192.168.0.66`) or serial console (`test.bin`, `192.168.0.225`). | No (manual) | https://openwrt.org/toh/tp-link/archer_c5_v4 |
| `dlink-dir-853-a1` | Changed: NOT simple web upload; post-2018 OEM UI requires encrypted image (`imgcrypt` on Linux) or serial TFTP (`initramfs-kernel.bin` -> LuCI `sysupgrade.bin`). | No (manual) | https://openwrt.org/toh/d-link/dir-853_a1 |
| `jcg-y2` | **Not found / unverified**: no OpenWrt wiki device page exists; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/jcg/jcg_y2 |
| `tplink-archer-c5-v1` | Confirmed: stock web UI (`http://192.168.0.1/`, `admin`/`admin`), System Tools -> Firmware Upgrade; added regional US/EU/IL, `openwrt.bin` rename, and browser referer warnings. | Yes (`192.168.0.1`) | https://openwrt.org/toh/tp-link/archer-c5-c7-wdr7500 |
| `tplink-eap225-v1` | Changed: requires stock v1.4.0 + SSH/malformed-username patch with legacy RSA <=1024-bit SSH client before flashing. | No (manual) | https://openwrt.org/toh/tp-link/eap225 |
| `tplink-eap225-v3` | Changed: requires enabling SSH (`192.168.0.254` fallback), running `cliclientd stopcs` over legacy ssh-rsa SSH, then uploading short-named factory image. | No (manual) | https://openwrt.org/toh/tp-link/eap225 |
| `tplink-eap225-outdoor-v1` | Changed: requires SSH `cliclientd stopcs` before web upload; added PoE 802.3af/at, v5.1.1 brick risk, and v3.20 (5.2.4+ UART-only) warnings. | No (manual) | https://openwrt.org/toh/tp-link/eap225 |
| `tplink-tl-wdr4310-v1` | Confirmed: flash factory image via stock web interface (`http://192.168.0.1`). | Yes (`192.168.0.1`) | https://openwrt.org/toh/tp-link/tl-wdr4310_v1 |
| `tplink-archer-c25-v1` | Confirmed: upload factory image via stock firmware upgrade menu (`http://192.168.0.1`). | Yes (`192.168.0.1`) | https://openwrt.org/toh/tp-link/archer_c25_v1 |
| `edimax-ra21s` | Confirmed: OEM web-interface factory upload at `http://192.168.1.1` (U-Boot serial option 2 on port 2 noted). | Yes (`192.168.1.1`) | https://openwrt.org/toh/edimax/gemini_rg21s |
| `edimax-rg21s` | Confirmed: OEM web-interface factory upload at `http://192.168.1.1` (U-Boot serial option 2 on port 2 noted). | Yes (`192.168.1.1`) | https://openwrt.org/toh/edimax/gemini_rg21s |
| `elecom-wrc-2533gst2` | **Not found / commit unreadable**: no wiki device page; techdata points to commit `3a8d65010d99`. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-2533gst2 |
| `elecom-wrc-1750gs` | **Not found / unverified**: no OpenWrt wiki device page exists; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-1750gs |
| `iodata-wnpr2600g` | **Not found / commit unreadable**: no wiki device page; techdata points to commit `12ab6ef5c377`. | No (manual) | https://openwrt.org/toh/hwdata/i-o_data/i-o_data_wnpr2600g |
| `asus-4g-ax56` | Changed: NOT web upload; use SSH `mtd-write` to `Kernel` partition or ASUS Rescue Mode TFTP (`192.168.1.1`, PC `192.168.1.10/24`). Added `fw_setenv` warning. | No (manual) | https://openwrt.org/toh/asus/4g-ax56 |
| `edimax-re23s` | **Not found / unverified**: no OpenWrt wiki device page exists; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/edimax/edimax_re23s |
| `edup-ep-rt2983` | Confirmed: stock web UI (`http://192.168.1.1`) factory upload (netis N6 page); added pre-installed OpenWrt 23.05 `sysupgrade -F -n` and recovery notes. | Yes (`192.168.1.1`) | https://openwrt.org/toh/netis/n6 |
| `elecom-wmc-m1267gst2` | **Not found / commit unreadable**: no wiki device page; techdata points to commit `927a77ecffd7`. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wmc-m1267gst2 |
| `elecom-wmc-s1267gs2` | **Not found / commit unreadable**: no wiki device page; techdata points to commit `61e8728d86d7`. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wmc-s1267gs2 |
| `elecom-wrc-1167ghbk2-s` | **Not found / unverified**: no wiki device page (2.4 GHz Wi-Fi unsupported in 25.12.3). | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-1167ghbk2-s |
| `elecom-wrc-1167gs2-b` | **Not found / unverified**: no wiki device page; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-1167gs2-b |
| `elecom-wrc-1167gst2` | Confirmed: OEM web interface upload of factory image (failsafe on LAN1). | Yes | https://openwrt.org/toh/elecom/wrc-1167gst2 |
| `elecom-wrc-1750gst2` | **Not found / unverified**: no wiki device page; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-1750gst2 |
| `elecom-wrc-1750gsv` | **Not found / unverified**: no wiki device page; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-1750gsv |
| `elecom-wrc-1900gst` | **Not found / unverified**: no wiki device page (2.4 GHz Wi-Fi unsupported in 25.12.3). | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-1900gst |
| `elecom-wrc-2533ghbk-i` | **Not found / unverified**: no wiki device page; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-2533ghbk-i |
| `elecom-wrc-2533gs2` | **Not found / unverified**: no wiki device page; removed generic upload step. | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-2533gs2 |
| `elecom-wrc-2533gst` | **Not found / unverified**: no wiki device page (2.4 GHz Wi-Fi unsupported in 25.12.3). | No (manual) | https://openwrt.org/toh/hwdata/elecom/elecom_wrc-2533gst |

One-button web-upload eligible count changed: `109` -> `88`. `tftp_flow` stays `{"tftp": 12, "put": 8}` and `ram_flow` stays `6`.

## Remaining
0 of 59 general web-upload guides remain in `resources/model_details.json`.
