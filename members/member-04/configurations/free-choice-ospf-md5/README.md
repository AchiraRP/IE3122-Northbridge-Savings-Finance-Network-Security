# OSPF MD5 Authentication

**Configuration type:** Free choice  
**Threat mapping:** Unauthorised OSPF routing updates on the branch-to-head-office link  
**Control / purpose:** Individual routing-protocol hardening choice


## Purpose

OSPF MD5 Authentication secures the OSPF adjacency between R-HO and R-BR over the simulated branch-to-head-office link. The report explains that both routers must use a matching message-digest key before OSPF accepts routing updates from the neighbour. This is intended to prevent unauthorised routing-information injection.

## Scope and values from the report

- **Routers:** R-HO and R-BR.
- **OSPF process:** 1.
- **Area:** 0.
- **Transit network:** `10.0.0.0/30`.
- **R-HO local network:** `192.168.10.0/24`.
- **R-BR local network:** `192.168.20.0/24`.
- **Interface:** GigabitEthernet0/1 on both routers.
- **Lab key shown in the report:** `NorthbridgeKey1`.

See [`commands.txt`](commands.txt). The file separates R-HO and R-BR commands and includes the report's deliberate mismatch test using `WrongKey` and the restoration of the correct key.

> [!CAUTION]
> `NorthbridgeKey1` and `WrongKey` are values reproduced from the academic Packet Tracer report. Treat them as lab-only demonstration strings; do not reuse them as production credentials.

## Verification recorded in the report

1. Before authentication, `show ip ospf neighbor` showed a FULL adjacency between the routers over GigabitEthernet0/1.
2. After authentication was enabled, `show ip ospf interface gigabitEthernet 0/1` reported message-digest authentication enabled and the neighbour remained FULL.
3. Changing the key on R-BR to `WrongKey` caused the neighbour relationship to drop to DOWN; the neighbour entry disappeared.
4. Restoring `NorthbridgeKey1` on R-BR allowed the adjacency to return to FULL.

## Evidence still to add

Add the final Packet Tracer file and screenshots of pre-authentication adjacency, interface authentication status, the mismatched-key failure, and restored FULL adjacency.

**Source:** submitted technical report, pages 47-51.
