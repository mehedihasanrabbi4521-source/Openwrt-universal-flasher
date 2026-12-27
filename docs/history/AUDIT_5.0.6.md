# 5.0.6 audit against the 5.0.0 LAN detection requirements
Method: source search and automated tests on Linux. "Present" means code exists, NOT that it works on hardware.

| Area | Present | Partial | Not confirmed / missing |
|---|---|---|---|
| A Ethernet hardware | chip maker by PCI/USB ID, multiple adapters, driver problem codes | compatibility (left to Windows) | real adapter tests |
| B Detection | ARP table, ping, DHCP/BOOTP, IPv4, range, multiple routers, gateway, adapter selection | IPv6 (neighbours), DHCP-less (MNDP, common IPs) | active ARP scanner |
| C Protocols | ARP, ICMP, DHCP, BOOTP, TFTP, TCP, UDP, HTTP(S), SSH, Telnet, DNS, mDNS, SSDP | | per-protocol hardware tests |
| D Identification | brand, model, MAC/OUI, IP, firmware, OpenWrt, web UI, SSH/Telnet ports | fingerprint coverage | accuracy on real routers |
| E Recovery | TFTP, BOOTP, TFTP boot requests | bootloader (serial log, TFTP file name), recovery services | network U-Boot console detection |
| F Drivers | detect, missing, errors, install, backup, restore, logs, offline INF matching | update (manual install), signatures (Windows enforces) | bundled driver files |
| G Built-in | Windows PowerShell/PnP queries, sockets, router and vendor databases | | direct IP Helper / Winsock API calls not checked |
| H Results | device table, services, confidence, CSV/JSON export, logs | dashboard (table only) | subnet/gateway/adapter status in one view |
| I Experience | scan, multiple results, manual range, history | live progress in the UI (not checked) | theme check of new text, one-click flow |
