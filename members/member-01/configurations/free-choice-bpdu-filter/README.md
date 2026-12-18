# BPDU Filter

**Configuration type:** Free choice  
**Threat mapping:** T3.2 - DHCP Spoofing / Rogue Device Insertion at Branch Offices  
**Control / purpose:** Individual STP hardening choice


## Purpose

BPDU Filter prevents BPDUs from being transmitted or received through the configured access interfaces. The report presents it as a way to prevent a rogue switch connected to an access port from influencing the Spanning Tree topology.

The report distinguishes BPDU Filter from Member 4's BPDU Guard: BPDU Guard disables a port after receiving a BPDU, while BPDU Filter suppresses BPDU transmission/reception at the configured interface.

## Scope

- **Threat:** T3.2 - DHCP Spoofing / Rogue Device Insertion at Branch Offices.
- **Switches:** SW-HO and SW-BR.
- **Interfaces:** FastEthernet0/2 through FastEthernet0/24 on both switches.
- **Commands:** See [`commands.txt`](commands.txt).

## Verification recorded in the report

The report pages 29-30 include:

1. Running-configuration verification on SW-HO showing PortFast and BPDU Filter on an access interface.
2. `show spanning-tree summary` on SW-HO.
3. Running-configuration verification on SW-BR.
4. `show spanning-tree summary` on SW-BR.

The report text does not describe a separate rogue-switch insertion test for this configuration. Do not claim such a test unless it is captured in the member's own Packet Tracer evidence.

## Evidence still to add

Add final Packet Tracer file(s), screenshots of the relevant interface configuration on both switches, and the Spanning Tree summary output from both switches.

**Source:** submitted technical report, pages 28-30. The command sequence was read from the embedded command screenshot on report page 29.
