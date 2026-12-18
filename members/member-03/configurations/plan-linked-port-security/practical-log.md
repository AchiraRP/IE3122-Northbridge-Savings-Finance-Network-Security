# Port Security - practical log

## Lab context

- Switch: SW-BR
- Protected port: FastEthernet0/2 (Fa0/2)
- Legitimate endpoint: PC-BR
- Test endpoint: Rogue-PC
- VLAN: 10
- Branch LAN: `192.168.20.0/24`
- Branch router gateway: `192.168.20.1`
- PC-BR address recorded in the baseline log: `192.168.20.100/24`

## Baseline

The common topology, router interfaces, DHCP client details, baseline PC-HO-to-PC-BR ping, and SW-BR port status are available under [`../../../../shared/evidence/baseline/`](../../../../shared/evidence/baseline/).

## Configuration applied

SW-BR Fa0/2 was configured as an access port with Port Security enabled, a maximum of one secure MAC, sticky MAC learning, and `shutdown` violation mode. The exact command script is in [`commands.txt`](commands.txt).

## Test sequence and observed result

1. PC-BR was connected to Fa0/2 and its MAC address was learned as a sticky secure MAC.
2. PC-BR was disconnected and Rogue-PC was connected to the same switch port.
3. A different source MAC triggered the Port Security violation.
4. The supplied evidence shows Fa0/2 in an err-disabled/secure-shutdown state and the security violation count incremented to one.
5. Rogue-PC was removed. Fa0/2 was manually recovered with `shutdown` and `no shutdown`.
6. PC-BR was reconnected and the final ping to `192.168.20.1` succeeded (4 sent, 4 received, 0% loss in the supplied screenshot).

## Evidence

| Step | Screenshot |
|---|---|
| Configuration and sticky-MAC verification | [`09_PortSecurity_Configuration_and_Verification.png`](evidence/09_PortSecurity_Configuration_and_Verification.png) |
| Violation verification | [`10_PortSecurity_Violation_Verification.png`](evidence/10_PortSecurity_Violation_Verification.png) |
| Err-disabled state | [`11_PortSecurity_Violation_ErrDisabled.png`](evidence/11_PortSecurity_Violation_ErrDisabled.png) |
| Port recovery | [`12_PortSecurity_Recovery.png`](evidence/12_PortSecurity_Recovery.png) |
| Final connectivity | [`13_PortSecurity_Final_Connectivity.png`](evidence/13_PortSecurity_Final_Connectivity.png) |

## Interpretation

This practical demonstrates endpoint/MAC restriction on a branch access port. It supports the unauthorised-device-insertion aspect of T3.2. It does not, by itself, validate DHCP server messages; DHCP Snooping is the direct rogue-DHCP protection in the group's plan.
