# BPDU Filter - practical log

## Objective and setup

- **Switches:** SW-HO and SW-BR.
- **Interfaces:** FastEthernet0/2 through FastEthernet0/24 on both switches.
- **Threat addressed in the report:** T3.2 - DHCP Spoofing / Rogue Device Insertion at Branch Offices.
- **Technique:** BPDU Filter with PortFast on the selected access-port range.

The report describes BPDU Filter as preventing BPDUs from being sent/received through the configured access interfaces, limiting a rogue switch's ability to influence the STP topology. It distinguishes BPDU Filter from BPDU Guard, which disables a port after BPDU reception.

## Configuration sequence

The exact command block is in [`commands.txt`](commands.txt). Apply the interface-range configuration separately on SW-HO and SW-BR.

## Verification recorded in the submitted report

1. SW-HO running configuration was checked to confirm PortFast and BPDU Filter on an access interface.
2. `show spanning-tree summary` was run on SW-HO.
3. SW-BR running configuration was checked.
4. `show spanning-tree summary` was run on SW-BR.

**Testing limitation:** The report pages 28-30 do not describe a separate rogue-switch insertion test for BPDU Filter. Add that only if the member actually performs and records it.

## Evidence to add

- SW-HO interface configuration output.
- SW-HO Spanning Tree summary.
- SW-BR interface configuration output.
- SW-BR Spanning Tree summary.
- Final Packet Tracer project file(s).

**Source:** submitted technical report, pages 28-30. The command block is visible in the image embedded on report page 29.
