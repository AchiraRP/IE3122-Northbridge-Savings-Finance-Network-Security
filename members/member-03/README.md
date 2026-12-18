# Member 3 - Pathiraja P.M.A.R.

## Assigned responsibilities

- **Threat models:** T3.1 Unauthorized Remote Access via Shared VPN; T3.2 DHCP Spoofing at Branch Offices.
- **Individual technology proposals:** single firewall in front of the border router; IPS integrated into the NGFW; 802.1X with centralised AAA backend; WireGuard for performance and simplicity.
- **Practical configurations:** Port Security (plan-linked) and Extended ACL - BYOD Network Isolation (free choice).

## Files in this folder

- [`threat-models.md`](threat-models.md) - both report-derived threat models.
- [`technology-proposals.md`](technology-proposals.md) - Member 3's four proposals and their group-selection outcomes.
- [`configurations/plan-linked-port-security/`](configurations/plan-linked-port-security/) - final Packet Tracer file, commands, practical log, and five original evidence screenshots.
- [`configurations/free-choice-extended-acl/`](configurations/free-choice-extended-acl/) - final Packet Tracer file, commands, practical log, and four original evidence screenshots.

## Shared baseline

The seven common topology/baseline screenshots and the original base `.pkt` file are stored centrally under [`../../shared/`](../../shared/). See the practical logs for the devices, interfaces, addressing, and baseline checks.

## Historical implementation note

An earlier Member 3 working log in the uploaded ZIP records UplinkFast as an initially considered second practical. It also records that the available Packet Tracer 2960 image did not accept `spanning-tree uplinkfast`, and the provided branch topology did not contain a redundant uplink for a meaningful failover demonstration. The **final submitted group report and Member 3 final folder use Extended ACL - BYOD Network Isolation** as the second configuration. This consolidated repository follows the final submitted configuration while retaining the implementation history here for transparency.
