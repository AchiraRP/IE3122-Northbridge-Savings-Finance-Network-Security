# OSPF MD5 Authentication - practical log

## Objective and setup

- **Routers:** R-HO and R-BR.
- **OSPF process:** 1.
- **Area:** 0.
- **Transit network:** `10.0.0.0/30`.
- **R-HO LAN:** `192.168.10.0/24`.
- **R-BR LAN:** `192.168.20.0/24`.
- **Transit interface:** GigabitEthernet0/1 on both routers.
- **Lab key shown in the report:** `NorthbridgeKey1`.

The report's objective is to require matching message-digest keys on the two OSPF peers so unauthorised routing updates are not accepted.

## Configuration sequence

See [`commands.txt`](commands.txt). Configure the matching area authentication and message-digest key on R-HO and R-BR.

## Verification sequence and observed results in the submitted report

1. **Before authentication:** `show ip ospf neighbor` showed a FULL adjacency.
2. **After configuration:** `show ip ospf interface gigabitEthernet 0/1` showed message-digest authentication enabled; the neighbour remained FULL.
3. **Mismatched-key test:** On R-BR, the key was changed to `WrongKey`. The report records that the neighbour relationship dropped from FULL to DOWN and the neighbour entry disappeared.
4. **Recovery:** The correct key `NorthbridgeKey1` was restored on R-BR. The adjacency returned to FULL.

## Evidence to add

- Pre-authentication neighbour state.
- Both router interface authentication configuration.
- Neighbour FULL state after authentication.
- DOWN/no-neighbour state during mismatched-key test.
- FULL adjacency after restoring the matching key.
- Final Packet Tracer file.

> [!CAUTION]
> The key strings are reproduced from the academic report for the Packet Tracer exercise only. Do not reuse them in a production environment.

**Source:** submitted technical report, pages 47-51.
