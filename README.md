# Northbridge Savings & Finance - Network Security Upgrade

**Module:** IE3122 - Network Security  
**Programme:** B.Sc. (Hons) in Information Technology, Sri Lanka Institute of Information Technology  
**Project type:** Group network-security assessment and Cisco Packet Tracer hardening demonstrations

This repository consolidates the four members' work for the Northbridge Savings & Finance network-security assignment. It is arranged so that each member owns a separate folder while the original group report, common Packet Tracer topology, and baseline evidence remain shared.

> [!NOTE]
> The submitted 55-page technical report is preserved under [`docs/report/`](docs/report/). Its Markdown companion is [`docs/report/report.md`](docs/report/report.md). The original SLIIT assignment brief was not among the files uploaded for this repository build; see [`docs/assignment/README.md`](docs/assignment/README.md).

## Project scenario

Northbridge Savings & Finance is a mid-sized financial-services provider with a head office and six branches. The report describes a flat network, limited perimeter protection, shared remote-access credentials, decentralised accounts, limited monitoring, weak physical access controls, legacy systems, and unmanaged BYOD devices. The group identifies eight threats and proposes a layered security plan with thirteen controls.

## Repository contents

| Path | Purpose |
|---|---|
| [`docs/assignment/`](docs/assignment/) | Location for the original SLIIT assignment brief |
| [`docs/report/`](docs/report/) | Original submitted technical report PDF and Markdown companion |
| [`shared/packet-tracer/`](shared/packet-tracer/) | Common starting Packet Tracer topology |
| [`shared/evidence/baseline/`](shared/evidence/baseline/) | Baseline topology and connectivity evidence used by the practical work |
| [`members/`](members/) | Separate threat models, technology proposals, configuration commands, practical notes, Packet Tracer files, and evidence for each member |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Folder rules and Git workflow for the four members |

## Member allocation

| Member | Threat models | Plan-linked configuration | Second configuration |
|---|---|---|---|
| [Member 1](members/member-01/README.md) - Vithanachchi T.K. | T1.1 ARP Spoofing; T1.2 TCP SYN Flood | Dynamic ARP Inspection (DAI) | BPDU Filter |
| [Member 2](members/member-02/README.md) - Nimeshani R.M.S. | T2.1 Vishing; T2.2 Ransomware via Legacy Systems | DHCP Snooping | Root Guard |
| [Member 3](members/member-03/README.md) - Pathiraja P.M.A.R. | T3.1 Shared VPN Access; T3.2 DHCP Spoofing | Port Security | Extended ACL - BYOD Isolation |
| [Member 4](members/member-04/README.md) - Sathurusinghe S.A.P.V. | T4.1 Layer 7 Banking Attack; T4.2 BYOD Malware | BPDU Guard | OSPF MD5 Authentication |

The responsibility allocation follows the group report's member-responsibility table (report page 2). The configuration folders include the commands and the written implementation details available in the submitted report. Where another member's Packet Tracer project or screenshots were not supplied, the evidence folder explains exactly what still needs to be added.

## Group technology decisions

The report's final group selections are:

| Area | Adopted group selection |
|---|---|
| VPN | Hybrid: IPsec site-to-site for branches plus a separate remote-access VPN |
| AAA | RADIUS |
| Network architecture | Dual-firewall screened subnet, with the router before both firewalls and the DMZ between them |
| IDS/IPS | IPS integrated into the NGFW |

Each member's original individual proposals and the comparative selection rationale are documented in the Markdown companion report and the relevant member's `technology-proposals.md` file.

## Packet Tracer work

The shared base topology is in [`shared/packet-tracer/NS-Base-Topology.pkt`](shared/packet-tracer/NS-Base-Topology.pkt). Baseline screenshots are stored centrally in [`shared/evidence/baseline/`](shared/evidence/baseline/).

Member 3's completed Packet Tracer files, command scripts, and original evidence screenshots are included. The other members' folders already contain report-derived Markdown documentation and command files; they should add their own final `.pkt` file(s), verification screenshots, and any additional practical notes to the relevant configuration folder.

## Suggested GitHub workflow

1. Create the group repository from this folder and push the initial contents to `main`.
2. Invite the other three members as repository collaborators.
3. Each member creates a branch such as `member-01/upload` and edits only their own folder.
4. Each member opens a pull request into `main`.
5. Review commands, `.pkt` files, screenshots, and README links before merging.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the exact workflow and contribution checklist.

## Before making the repository public

The original report PDF includes the students' names and student IDs and an appendix link to the earlier Member 3-only repository. Keep the submitted PDF unchanged as the source record, but obtain the group's approval and consider publishing a redacted public copy if any member does not want their student ID displayed. The Markdown companion points to this consolidated repository structure rather than changing the original PDF.

## Source basis

The repository was assembled from the uploaded 55-page IE3122 group technical report and the uploaded Member 3 project ZIP. It does not claim to contain unprovided original assignment instructions or unprovided members' Packet Tracer screenshots/files.
