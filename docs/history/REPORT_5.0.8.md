# 5.0.8 report: INCOMPLETE (targeted fixes, not the full requirement list)

## Fixed
Driver INF subsystem/revision matching; adapter order in LAN scan; per-adapter MikroTik discovery on Windows; crash on unexpected driver-details output.
The per-adapter MikroTik change has no test and needs a Windows check.

## Not done
- Not audited line by line: ICMP, DHCP, BOOTP, IPv6, TCP/UDP, HTTP(S), SSH, Telnet, TFTP, mDNS, SSDP, Firewall handling, OUI, fingerprinting, firmware identification, recovery detection, dashboard.
- No new features were added for any of the seven areas. No plain-language message for Windows port conflicts was added.

## Not verified
- No Windows 10/11, router or adapter hardware tests. No .exe or installer was built (needs Windows).
- 19 tests are skipped in this environment. Ruff and pip-audit were not run.

## LAN Detection pass (supersedes the LAN lines above)
Added: DHCP check errors are shown; port-conflict/permission messages; prefix-aware sweep; guidance for no-DHCP and overlapping adapters; Firewall hint.

### Tested (automated, Linux, simulated)
Port messages, DHCP bind failure, sweep ranges and adapter order, adapter guidance, plus the existing suite.

### Untested
Everything on Windows 10/11 and real hardware: ARP (SendARP), adapter queries, DHCP/BOOTP/TFTP sockets and their Windows error codes, IPv6 neighbours, MNDP per adapter, the new on-screen messages in the Qt UI.

### Unsupported or still open
- Two routers with the same IP on different adapters are merged (TCP probes are not bound to an adapter).
- IPv6: link-local neighbours only.
- A static-IP router outside the adapter's subnet is not found (except by MikroTik discovery); the app does not change adapter settings.
- BOOTP/DHCP is listen-only; no address is served.
- Firewall rules are not read or changed; no elevation is requested for listening.
- Adapters Windows does not report as 802.3 or 802.11 are not used for router discovery.
- ICMP, mDNS and SSDP errors are still silent.
- New messages are English only.
