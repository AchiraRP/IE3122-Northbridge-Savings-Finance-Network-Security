# BPDU Guard

**Configuration type:** Plan-linked  
**Threat mapping:** T3.2 - DHCP Spoofing / Rogue Device Insertion at Branch Offices  
**Control / purpose:** Control 2 - Layer 2 Security Hardening


## Purpose

BPDU Guard protects an access-layer port by disabling it when a BPDU is received. The report explains that an ordinary end-user PC does not send BPDUs, while a rogue switch does. Disabling the port prevents the inserted switch from influencing the switching topology.

## Scope

- **Threat:** T3.2 - DHCP Spoofing / Rogue Device Insertion at Branch Offices.
- **Group control:** Control 2 - Layer 2 Security Hardening.
- **Device/interface used for demonstration:** SW-BR FastEthernet0/3.
- The report says Fa0/3 was used as a spare port so the live PC-BR port Fa0/2 was not disrupted. It states that a full deployment would apply BPDU Guard to every access port, Fa0/2 through Fa0/24.

## Configuration and testing

See [`commands.txt`](commands.txt). The report's demonstrated sequence is:

1. Apply PortFast and BPDU Guard on SW-BR Fa0/3.
2. Verify normal status using `show interfaces status` and `show interfaces fastEthernet 0/3`.
3. Connect an unconfigured 2960-24TT switch named Rogue-Switch to Fa0/3. Since a switch sends BPDUs by default, this triggers BPDU Guard.
4. Verify the resulting interface state using `show interfaces status`.
5. Disconnect Rogue-Switch and recover the port with `shutdown` and `no shutdown`.

## Evidence still to add

Add the final Packet Tracer file and screenshots for the initial port state, interface configuration, rogue-switch test/err-disabled state, recovery, and final interface status. These screenshots were not in the uploaded Member 3 ZIP.

**Source:** submitted technical report, pages 44-46.
