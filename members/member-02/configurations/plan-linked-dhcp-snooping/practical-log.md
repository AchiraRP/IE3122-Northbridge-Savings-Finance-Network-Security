# DHCP Snooping - practical log

## Objective and setup

- **VLAN:** 10.
- **Trusted DHCP-facing interface:** Fa0/1.
- **Untrusted access range:** Fa0/2-24.
- **Rate limit:** 10 pps on the untrusted range.
- **Threat context:** Rogue/unauthorised DHCP server activity at Layer 2.
- **Group control:** Control 2 - Layer 2 Security Hardening.

The report does not explicitly state the switch hostname in this subsection. Record the actual device name shown in the final Packet Tracer simulation when adding evidence.

## Configuration sequence

See [`commands.txt`](commands.txt). The script enables DHCP Snooping globally and for VLAN 10, trusts Fa0/1, and applies the rate limit to Fa0/2-24.

## Verification recorded in the submitted report

- `show ip dhcp snooping` was used to check the global/VLAN state, trusted interface, and rate limits.
- `show ip dhcp snooping binding` showed that a client binding had been learned on Fa0/2.
- The report's evidence summary states that VLAN 10 snooping was enabled, Fa0/1 was trusted, rate limiting was applied to untrusted access ports, and a DHCP binding was learned.

## Evidence to add

- Switch hostname and relevant topology view.
- DHCP Snooping configuration output.
- Trusted/untrusted interface and rate-limit output.
- DHCP Snooping binding table.
- Final Packet Tracer file.

The report does not describe a separate rogue-DHCP-server attack-injection test in this section. Do not claim one was performed unless additional evidence is captured.

**Source:** submitted technical report, pages 31-32.
