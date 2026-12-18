# Port Security

**Configuration type:** Plan-linked  
**Threat mapping:** T3.2 - DHCP Spoofing at Branch Offices / unauthorised device insertion  
**Control / purpose:** Control 2 - Layer 2 Security Hardening


## Purpose

Port Security restricts a switch access port to an authorised MAC address. The final implementation described in the report limits SW-BR FastEthernet0/2 to one secure MAC address, uses sticky MAC learning, and shuts down the port when a different MAC address is detected.

## Threat and control mapping

- **Threat:** T3.2 - DHCP Spoofing at Branch Offices.
- **Group control:** Control 2 - Layer 2 Security Hardening.
- **Switch/interface:** SW-BR FastEthernet0/2.
- **Maximum secure MAC addresses:** 1.
- **Learning method:** Sticky MAC.
- **Violation action:** Shutdown.

Port Security complements DHCP Snooping by controlling which endpoint MAC may use the protected access port. DHCP Snooping remains the direct control that distinguishes trusted and untrusted DHCP-server-facing ports; Port Security should not be described as a replacement for DHCP Snooping.

## Configuration

The command sequence in [`commands.txt`](commands.txt) matches the submitted report and the Member 3 command script supplied in the ZIP.

## Verification and observed result

The submitted report (pages 34-38) and supplied practical evidence record this sequence:

1. Port Security was verified on SW-BR Fa0/2 using `show port-security interface fastEthernet 0/2` and `show interfaces status`.
2. PC-BR's legitimate MAC address was learned as a sticky secure MAC.
3. PC-BR was disconnected and Rogue-PC, with a different MAC address, was connected to the same port.
4. The violation placed Fa0/2 into shutdown/err-disabled state.
5. The rogue device was removed and Fa0/2 was manually recovered with `shutdown` followed by `no shutdown`.
6. PC-BR was reconnected and final connectivity was checked with `ping 192.168.20.1`.

## Evidence included

- [`09_PortSecurity_Configuration_and_Verification.png`](evidence/09_PortSecurity_Configuration_and_Verification.png)
- [`10_PortSecurity_Violation_Verification.png`](evidence/10_PortSecurity_Violation_Verification.png)
- [`11_PortSecurity_Violation_ErrDisabled.png`](evidence/11_PortSecurity_Violation_ErrDisabled.png)
- [`12_PortSecurity_Recovery.png`](evidence/12_PortSecurity_Recovery.png)
- [`13_PortSecurity_Final_Connectivity.png`](evidence/13_PortSecurity_Final_Connectivity.png)

Shared baseline evidence is stored once in [`../../../../shared/evidence/baseline/`](../../../../shared/evidence/baseline/).

## Packet Tracer file

[`Northbridge_Member3_PortSecurity.pkt`](packet-tracer/Northbridge_Member3_PortSecurity.pkt)

**Source:** submitted technical report, pages 34-38, plus the supplied Member 3 ZIP (`05-Final/`).
