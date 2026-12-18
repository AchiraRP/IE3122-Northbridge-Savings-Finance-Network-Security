# DHCP Snooping

**Configuration type:** Plan-linked  
**Threat mapping:** Rogue / unauthorised DHCP server activity at branch/access Layer 2  
**Control / purpose:** Control 2 - Layer 2 Security Hardening


## Purpose

DHCP Snooping protects the Layer 2 network from rogue or unauthorised DHCP servers. The report's design marks the port connected to the legitimate DHCP server as trusted and leaves the other access ports untrusted with a DHCP rate limit.

## Configuration as recorded

- **VLAN:** 10.
- **Trusted interface:** FastEthernet0/1 (described as the legitimate DHCP-server-facing port).
- **Untrusted interface range:** FastEthernet0/2-24.
- **Rate limit:** 10 packets per second on the untrusted range.
- The report does not explicitly name the switch in the DHCP Snooping subsection. Member 2 should record the exact switch name shown by the final Packet Tracer file in the evidence log.

See [`commands.txt`](commands.txt).

## Verification recorded in the report

- `show ip dhcp snooping` was used to check that snooping is enabled for VLAN 10, Fa0/1 is trusted, and the rate limit is present on the other ports.
- `show ip dhcp snooping binding` was used to inspect the learned binding table. The report says a client binding was learned on Fa0/2.
- The evidence summary confirms DHCP Snooping on VLAN 10, a trusted Fa0/1, rate limiting on untrusted access ports, and a learned DHCP binding.

## Evidence still to add

Add the final Packet Tracer file and screenshots of the configuration, `show ip dhcp snooping`, and `show ip dhcp snooping binding`. Show the device name and interface labels so the trusted DHCP uplink is clear.

**Source:** submitted technical report, pages 31-32.
