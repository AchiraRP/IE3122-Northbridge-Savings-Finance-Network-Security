# Extended ACL - BYOD Network Isolation

**Configuration type:** Free choice  
**Threat mapping:** T4.2 - Malware via BYOD / Unmanaged Personal Devices  
**Control / purpose:** Control 1 - Network Segmentation


## Purpose

The Extended ACL creates a network-level access-control boundary for a separate BYOD VLAN. It denies traffic from the BYOD network to the internal Head Office subnet and permits other traffic. This demonstrates segmentation and isolation of unmanaged personal devices.

> [!WARNING]
> The ACL does **not** detect, scan for, or remove malware. It reduces network exposure by restricting communication from the BYOD segment to the protected internal subnet.

## Network and VLAN setup

| Item | Value |
|---|---|
| VLAN ID | 50 |
| VLAN name | `BYOD_GUEST` |
| BYOD subnet | `192.168.50.0/24` |
| BYOD default gateway | `192.168.50.1` |
| Internal Head Office subnet | `192.168.10.0/24` |
| ACL name | `BYOD-ISOLATION` |
| ACL direction/interface | Inbound on R-HO `GigabitEthernet0/0.50` |

The VLAN/access-port/trunk setup is performed on SW-HO. Router-on-a-stick subinterfaces are configured on R-HO. See [`commands.txt`](commands.txt).

## Verification and observed result

The submitted report (pages 39-43) and supplied Member 3 practical evidence record:

1. Before the ACL was applied, BYOD-PC (`192.168.50.100`) could reach PC-HO (`192.168.10.100`); this was the baseline condition.
2. ACL `BYOD-ISOLATION` was configured to deny IP traffic from `192.168.50.0/24` to `192.168.10.0/24`, then permit other IP traffic.
3. `show access-lists BYOD-ISOLATION` showed four matches on the deny entry during the reported test.
4. `show ip interface gigabitEthernet 0/0.50` confirmed that `BYOD-ISOLATION` was applied inbound on Gi0/0.50.
5. After the ACL was applied, traffic from the BYOD network to the internal `192.168.10.0/24` network was blocked.

## Evidence included

- [`14_ExtendedACL_Before_Baseline.png`](evidence/14_ExtendedACL_Before_Baseline.png)
- [`15_ExtendedACL_Before_After_Comparison.png`](evidence/15_ExtendedACL_Before_After_Comparison.png)
- [`16_ExtendedACL_Hit_Counter.png`](evidence/16_ExtendedACL_Hit_Counter.png)
- [`17_ExtendedACL_Interface_Verification.png`](evidence/17_ExtendedACL_Interface_Verification.png)

## Packet Tracer file

[`Northbridge_Member3_ExtendedACL.pkt`](packet-tracer/Northbridge_Member3_ExtendedACL.pkt)

**Source:** submitted technical report, pages 39-43, plus the supplied Member 3 ZIP (`05-Final/`).
