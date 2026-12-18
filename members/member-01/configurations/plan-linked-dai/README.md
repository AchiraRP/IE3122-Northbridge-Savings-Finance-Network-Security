# Dynamic ARP Inspection (DAI)

**Configuration type:** Plan-linked  
**Threat mapping:** T1.1 - Layer 2 ARP Spoofing  
**Control / purpose:** Control 2 - Layer 2 Security Hardening


## Purpose

Dynamic ARP Inspection validates ARP messages against the DHCP Snooping binding table and discards ARP messages whose IP-to-MAC mapping is not valid in that table. The report explains that ordinary ARP does not authenticate unsolicited replies, allowing an attacker to impersonate the gateway and attempt a man-in-the-middle attack.

## Threat and control mapping

- **Threat:** T1.1 - Layer 2 ARP Spoofing.
- **Group control:** Control 2 - Layer 2 Security Hardening.
- **Device stated in report:** SW-HO.
- **VLAN:** 10 (HO-LAN).
- **Prerequisite:** DHCP Snooping must populate a binding table before DAI can use it.

## Configuration

The report's command screenshot on page 25 first enables DHCP Snooping for VLAN 10, trusts the DHCP-server uplink on Fa0/1, applies a rate limit to Fa0/2-24, enables DAI on VLAN 10, and trusts Fa0/1 for ARP inspection. See [`commands.txt`](commands.txt).

## Verification recorded in the report

The report describes these checks on pages 25-27:

1. DHCP Snooping binding table contains PC-HO mapping `192.168.10.100` to `00:01:43:10:A5:C0` on VLAN 10.
2. DAI is enabled on VLAN 10.
3. Fa0/1 is trusted and the remaining listed ports are untrusted.
4. The DAI statistics show 11 forwarded legitimate ARP packets; the report notes that drop counters are available when spoofed ARP is detected. The report does not document a separate injected spoofed-ARP packet test.
5. Access ports are assigned to VLAN 10 (HO-LAN).
6. Vlan10 is up with management IP `192.168.10.2`; the management default gateway is `192.168.10.1`.

## Evidence still to add

Add Member 1's Packet Tracer file and screenshots for the configuration, DHCP Snooping binding table, DAI VLAN status, trusted/untrusted interfaces, DAI statistics, VLAN membership, interface status, and default gateway. Use the shared baseline images where they are the same starting-state checks.

**Source:** submitted technical report, pages 24-27. The DAI command block was read from the embedded command screenshot on report page 25.
