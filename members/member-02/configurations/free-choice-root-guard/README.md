# Root Guard

**Configuration type:** Free choice  
**Threat mapping:** Unexpected switch attempting to become STP root  
**Control / purpose:** Individual STP hardening choice


## Purpose

Root Guard protects the Spanning Tree topology by preventing a protected port from accepting superior BPDUs that would allow an unexpected switch to become the STP root. The submitted report describes applying it to an interface range to prevent an unexpected switch from changing root-bridge placement.

## Configuration as recorded

- **Interface range:** FastEthernet0/2-24.
- **Command:** `spanning-tree guard root`.
- The report does not explicitly identify the switch name in this subsection. Member 2 should record the actual switch used in the Packet Tracer demonstration.

See [`commands.txt`](commands.txt).

## Verification recorded in the report

The report states that `show spanning-tree summary` is used to view PVST mode, active VLANs, and current STP port status after applying Root Guard. The report does not describe a separate superior-BPDU/rogue-root test in this section.

## Evidence still to add

Add the final Packet Tracer file, the interface-range configuration, Spanning Tree summary, and (if performed) a documented superior-BPDU/root-guard test with observed output. Do not mark that test complete until screenshots exist.

**Source:** submitted technical report, page 33.
