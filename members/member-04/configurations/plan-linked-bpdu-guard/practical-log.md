# BPDU Guard - practical log

## Objective and setup

- **Switch:** SW-BR.
- **Demonstration port:** FastEthernet0/3 (spare port).
- **Live PC-BR port:** Fa0/2 (left connected during the test).
- **Rogue device:** Unconfigured 2960-24TT switch named Rogue-Switch.
- **Threat:** T3.2 - DHCP Spoofing / Rogue Device Insertion at Branch Offices.
- **Group control:** Control 2 - Layer 2 Security Hardening.

The report says Fa0/3 was used rather than the live PC-BR Fa0/2 to avoid disrupting connectivity. It states that a full deployment would apply BPDU Guard to every access port, Fa0/2 through Fa0/24.

## Configuration and test sequence

1. Configure PortFast and BPDU Guard on SW-BR Fa0/3 using [`commands.txt`](commands.txt).
2. Verify the port is initially up using `show interfaces status` and `show interfaces fastEthernet 0/3`.
3. Connect Rogue-Switch to Fa0/3. As a switch sends BPDUs during normal STP operation, BPDU Guard is triggered.
4. Check `show interfaces status` to confirm the port's state after the BPDU is received.
5. Remove Rogue-Switch and recover the port using `shutdown` and `no shutdown`.
6. Verify the interface status again.

## Evidence status

The submitted report describes the test and recovery sequence on pages 44-46, but the supplied ZIP did not contain Member 4's screenshots. Add screenshots showing initial state, configuration, rogue-switch connection/err-disabled state, recovery, and final state.

**Source:** submitted technical report, pages 44-46.
