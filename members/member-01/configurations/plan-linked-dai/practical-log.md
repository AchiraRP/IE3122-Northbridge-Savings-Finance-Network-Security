# Dynamic ARP Inspection - practical log

## Objective and setup

- **Switch:** SW-HO (head-office switch)
- **Protected VLAN:** VLAN 10 (`HO-LAN`)
- **DHCP server-facing interface:** Fa0/1 (trusted)
- **Other access interfaces:** Fa0/2-24 (untrusted; DHCP rate limit 10 pps)
- **Threat:** T1.1 - Layer 2 ARP Spoofing
- **Group control:** Control 2 - Layer 2 Security Hardening

The report explains that DAI relies on the DHCP Snooping binding table. DHCP Snooping is therefore enabled first.

## Configuration sequence

The exact IOS command sequence is in [`commands.txt`](commands.txt). It enables DHCP Snooping on VLAN 10, trusts Fa0/1 for DHCP, applies a 10 pps limit to Fa0/2-24, enables DAI on VLAN 10, and trusts Fa0/1 for ARP inspection.

## Verification recorded in the submitted report

| Check | Recorded result |
|---|---|
| DHCP Snooping binding table | PC-HO binding was shown as `192.168.10.100` to `00:01:43:10:A5:C0` on VLAN 10. |
| DAI VLAN status | DAI was shown as active on VLAN 10. |
| Trusted/untrusted interfaces | Fa0/1 was trusted; the other listed interfaces were untrusted. |
| DAI statistics | 11 ARP packets were forwarded; the report notes drop counters are available if spoofed ARP is detected. |
| VLAN status | Access ports were assigned to VLAN 10 (`HO-LAN`). |
| Management interface | Vlan10 was up with IP `192.168.10.2`; management default gateway was `192.168.10.1`. |

**Testing limitation:** The report does not describe a separately injected spoofed ARP packet and a resulting drop. Do not state that an active spoofed-ARP attack was blocked unless Member 1 adds evidence of that test.

## Evidence to add

- DHCP Snooping/DAI configuration output.
- Binding table output.
- DAI VLAN status.
- Trusted and untrusted interface output.
- DAI statistics.
- VLAN, interface, and management default-gateway verification.
- Final Member 1 Packet Tracer project.

**Source:** submitted technical report, pages 24-27. The DAI configuration itself is visible in the screenshot on report page 25.
