# Root Guard - practical log

## Objective and setup

- **Technique:** `spanning-tree guard root`.
- **Interface range:** FastEthernet0/2-24.
- **Threat context:** An unexpected switch attempting to influence STP root-bridge placement.

The report describes Root Guard as protecting the Spanning Tree topology by preventing an unexpected switch from becoming the root on protected ports. The report does not explicitly name the switch hostname in this subsection; record the actual device used in the simulation.

## Configuration sequence

See [`commands.txt`](commands.txt). The command applies Root Guard to Fa0/2-24.

## Verification recorded in the submitted report

The report states that `show spanning-tree summary` was used after applying Root Guard to inspect PVST mode, active VLANs, and current STP port status.

**Testing limitation:** The report does not describe a separate superior-BPDU test or provide a detailed root-inconsistent output in this section. Add such a test only if it is performed and captured.

## Evidence to add

- Device hostname and topology view.
- Interface-range configuration showing Root Guard.
- Spanning Tree summary after configuration.
- If tested, superior-BPDU test and resulting port state.
- Final Packet Tracer project file.

**Source:** submitted technical report, page 33.
