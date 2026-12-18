# Extended ACL - BYOD Network Isolation practical log

## Objective

Create a separate BYOD/Guest VLAN and prevent traffic originating from that segment from reaching the internal Head Office subnet, while allowing other IP traffic not matched by the deny rule.

## Network details

| Item | Value |
|---|---|
| Switch | SW-HO |
| Router | R-HO |
| VLAN | 50 (`BYOD_GUEST`) |
| BYOD subnet | `192.168.50.0/24` |
| BYOD gateway | `192.168.50.1` |
| Internal subnet | `192.168.10.0/24` |
| Internal gateway | `192.168.10.1` |
| BYOD test host | BYOD-PC (`192.168.50.100`) |
| Internal test host | PC-HO (`192.168.10.100`) |
| ACL | `BYOD-ISOLATION` |
| Applied | Inbound on R-HO `GigabitEthernet0/0.50` |

## Implementation

1. VLAN 50 (`BYOD_GUEST`) was created on SW-HO.
2. FastEthernet0/4 was configured as an access port in VLAN 50.
3. FastEthernet0/3 was configured as a trunk.
4. R-HO was configured with router-on-a-stick subinterfaces for VLAN 10 and VLAN 50.
5. `BYOD-ISOLATION` was configured to deny IP traffic from `192.168.50.0/24` to `192.168.10.0/24`, followed by `permit ip any any`.
6. The ACL was applied inbound on Gi0/0.50.

Exact commands are in [`commands.txt`](commands.txt).

## Test sequence and observed result

- Before the ACL, BYOD-PC (`192.168.50.100`) could ping PC-HO (`192.168.10.100`).
- After the ACL, traffic from the BYOD subnet to the internal subnet was blocked.
- `show access-lists BYOD-ISOLATION` showed four matches on the deny entry during the recorded test.
- `show ip interface gigabitEthernet 0/0.50` showed the inbound ACL as `BYOD-ISOLATION`.

## Evidence

| Step | Screenshot |
|---|---|
| Before-ACL baseline | [`14_ExtendedACL_Before_Baseline.png`](evidence/14_ExtendedACL_Before_Baseline.png) |
| Before/after comparison | [`15_ExtendedACL_Before_After_Comparison.png`](evidence/15_ExtendedACL_Before_After_Comparison.png) |
| ACL hit counter | [`16_ExtendedACL_Hit_Counter.png`](evidence/16_ExtendedACL_Hit_Counter.png) |
| Interface application verification | [`17_ExtendedACL_Interface_Verification.png`](evidence/17_ExtendedACL_Interface_Verification.png) |

## Security interpretation and limitation

The ACL isolates the BYOD subnet from the specified internal Head Office subnet. It does not inspect endpoint files, detect malware, or clean infected devices. It is a network segmentation/access-control measure that reduces the reach of an unmanaged device.
