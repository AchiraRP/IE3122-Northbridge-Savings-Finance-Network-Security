# Northbridge Savings & Finance - Network Security Upgrade

## Markdown companion to the submitted technical report

**Module:** IE3122 - Network Security  
**Institution:** Sri Lanka Institute of Information Technology  
**Programme:** B.Sc. (Hons) in Information Technology  
**Source PDF:** [`Northbridge_Network_Security_Technical_Report.pdf`](Northbridge_Network_Security_Technical_Report.pdf)

> [!IMPORTANT]
> This Markdown file is a structured companion to the original submitted report. It reorganises the report's key content for navigation in GitHub; it does not replace the submitted PDF. Detailed individual threat models and configuration command sets are maintained in the member folders.

## 1. Introduction and scenario

Northbridge Savings & Finance is a mid-sized regional financial-services provider with a head office and six branches. It offers personal banking, small-business loans, and digital-payment services. The report describes a network that has developed organically over more than a decade without formal segmentation, dedicated firewalls, centralised authentication, or intrusion-detection capability. Remote access relies on one shared VPN account, and devices and applications maintain separate local user accounts.

The review was commissioned before a planned integration with two third-party payment processors. The report responds with eight threat models, a combined layered security plan, evaluation of four mandatory technology areas, and eight Cisco Packet Tracer hardening configurations.

## 2. Team allocation and individual threat models

| Member | Threats | Detailed Markdown |
|---|---|---|
| Member 1 - Vithanachchi T.K. | T1.1 Layer 2 ARP Spoofing; T1.2 Layer 4 TCP SYN Flood | [`threat-models.md`](../../members/member-01/threat-models.md) |
| Member 2 - Nimeshani R.M.S. | T2.1 Voice Phishing (Vishing); T2.2 Ransomware Propagation via Legacy Systems | [`threat-models.md`](../../members/member-02/threat-models.md) |
| Member 3 - Pathiraja P.M.A.R. | T3.1 Unauthorized Remote Access via Shared VPN; T3.2 DHCP Spoofing at Branch Offices | [`threat-models.md`](../../members/member-03/threat-models.md) |
| Member 4 - Sathurusinghe S.A.P.V. | T4.1 Layer 7 Attack on Online Banking Portal; T4.2 Malware via Unmanaged Personal Devices (BYOD) | [`threat-models.md`](../../members/member-04/threat-models.md) |

The member responsibility allocation follows page 2 of the submitted report. The risk ratings shown in the detailed files preserve the report's ratings: T1.1 High, T1.2 High, T2.1 High, T2.2 High, T3.1 High, T3.2 Medium, T4.1 High, and T4.2 High.

## 3. Combined layered security plan

The group selected thirteen controls and mapped each one to the threats it addresses.

| # | Proposed control | Threats addressed |
|---:|---|---|
| 1 | Network segmentation using VLANs | T1.1, T2.2, T3.1, T3.2, T4.2 |
| 2 | Layer 2 security hardening using DHCP Snooping and Dynamic ARP Inspection | T1.1, T3.2 |
| 3 | Next-Generation Firewall (NGFW), including deep packet inspection, SYN-flood/DoS prevention, and IPS | T1.2, T2.2 |
| 4 | Web Application Firewall (WAF) | T4.1 |
| 5 | Centralised logging and SIEM | T1.1, T1.2, T2.1, T3.1, T4.1 |
| 6 | Centralised AAA (RADIUS/TACACS+) with MFA | T2.1, T3.1 |
| 7 | Security-awareness training programme | T2.1, T4.2 |
| 8 | Documented patch-management policies and procedures | T2.2, T4.2 |
| 9 | BYOD policy with Mobile Device Management enforcement | T4.2 |
| 10 | Incident-response plan | T2.1, T2.2 |
| 11 | Backup testing and disaster-recovery plan | T2.2 |
| 12 | Advanced physical access control: locked cabinets, badge checking, biometric access controls, CCTV | T3.2 |
| 13 | Data-classification and encryption policy for data in transit and at rest | T1.1 |

### 3.1 Function-by-category mapping

The report's dual-axis mapping is reproduced below. Numbers refer to the thirteen controls listed above.

| Function | Administrative | Technical | Physical |
|---|---|---|---|
| Preventive | 7, 8, 9, 13 | 1, 2, 3, 4, 6, 8, 9, 13 | 12 |
| Deterrent | - | - | 12 |
| Detective | - | 3, 5, 6 | - |
| Corrective | 8, 10 | 8 | - |
| Recovery | 10, 11 | 11 | - |
| Compensating | - | 1 | - |

### 3.2 Control-minimisation rationale

The group combined controls when they addressed the same underlying weakness rather than creating separate controls for every threat. The report estimates that a threat-by-threat approach could have produced around 18-20 controls, increasing cost and management effort.

Key examples from the report:

- **Centralised logging and SIEM:** one organisation-wide monitoring capability addresses visibility gaps across ARP spoofing, SYN flood, vishing, shared VPN misuse, and SQL injection.
- **DHCP Snooping and DAI:** DHCP Snooping builds the binding table that DAI uses to validate ARP messages, so the two are grouped under Layer 2 Security Hardening.
- **Centralised AAA with MFA:** AAA, individual accounts, and stronger authentication are treated as one combined control.
- **SYN-flood protection inside the NGFW:** the group did not add a separate anti-DDoS appliance; the report proposes using NGFW capabilities such as stateful inspection and SYN-cookie protection.
- **Intentional overlap:** network segmentation and data classification/encryption both address ARP-spoofing consequences but mitigate different outcomes. Segmentation limits movement; encryption protects information even when an attacker gains network access.

## 4. Individual mandatory technology proposals

Each member proposed an option in four areas: network architecture, IDS/IPS, AAA, and VPN.

| Member | Network architecture | IDS/IPS | AAA | VPN |
|---|---|---|---|---|
| 1 | Single firewall behind the border router | Inline IPS at the perimeter | RADIUS for remote access and VPN | Site-to-site IPsec for branch connectivity |
| 2 | Dual firewall, router before both (screened subnet) | Detective IDS with analyst review | TACACS+ for administrative/contractor access | SSL/TLS VPN for remote staff and contractors |
| 3 | Single firewall in front of the border router | IPS integrated into the NGFW | 802.1X with centralised AAA backend | WireGuard for performance and simplicity |
| 4 | Dual firewall, router between the two | IPS with evasion-aware placement | Cloud identity provider using SAML/MFA | Hybrid IPsec site-to-site plus separate remote-access VPN |

Member-specific proposal explanations are in each `members/member-XX/technology-proposals.md` file.

## 5. Group technology evaluation and final selection

### 5.1 VPN

**Final selection:** Hybrid IPsec site-to-site VPN for branches plus a separate remote-access VPN (Member 4's proposal).

The group treated branch-to-head-office connectivity and remote-user access as separate use cases. The hybrid approach separates the two, so a compromise of the remote-access system does not automatically become branch trunk traffic. Site-to-site IPsec alone leaves the shared remote-access accountability issue unresolved. SSL/TLS VPN directly addresses remote users but does not itself provide the branch site-to-site design. WireGuard was considered lightweight and easier to audit, but the group identified lower universality and potential difficulty with legacy branch infrastructure. The selected trade-off is operating two VPN systems.

### 5.2 AAA

**Final selection:** RADIUS (Member 1's proposal).

The group selected RADIUS as the practical centralised remote-access authentication foundation to replace the shared VPN account with individual accounts. TACACS+ was considered more suitable for granular administrative command authorisation. 802.1X was considered strong for port-based access control but would require switch capability and changes across six branches. A cloud identity provider would require SAML/OAuth support that the report says may not be present on legacy systems.

### 5.3 Network architecture

**Final selection:** Dual-firewall screened subnet, with the router before both firewalls and the DMZ between the firewalls (Member 2's proposal).

The public online portal and payment-processor-facing services are placed in a DMZ between two firewalls, with the internal network and core database behind the second firewall. This adds defence in depth between a compromised public service and the core banking network. The group accepted the higher cost and configuration complexity because the report considered non-standard alternatives an operational risk for an organisation without dedicated internal security specialists.

### 5.4 IDS/IPS

**Final selection:** IPS integrated into the NGFW (Member 3's proposal).

The group preferred an integrated capability to avoid purchasing and managing a separate appliance. The report notes the trade-off that the specific IPS capabilities depend on the NGFW vendor. A standalone inline IPS needs tuning to avoid false positives; a detective IDS depends on analyst review time; evasion-aware sensors close to critical hosts increase cost and complexity.

## 6. Network-hardening configurations

The report describes eight configurations against a shared head-office/branch topology. The table below shows where each configuration is maintained in this repository.

| Member | Configuration | Type | Report threat/control relationship | Repository location |
|---|---|---|---|---|
| 1 | Dynamic ARP Inspection (DAI) | Plan-linked | T1.1 / Control 2 - Layer 2 Security Hardening | [`member-01/configurations/plan-linked-dai/`](../../members/member-01/configurations/plan-linked-dai/) |
| 1 | BPDU Filter | Free choice | T3.2 / rogue-device insertion at branch offices | [`member-01/configurations/free-choice-bpdu-filter/`](../../members/member-01/configurations/free-choice-bpdu-filter/) |
| 2 | DHCP Snooping | Plan-linked | Rogue DHCP-server protection / Control 2 | [`member-02/configurations/plan-linked-dhcp-snooping/`](../../members/member-02/configurations/plan-linked-dhcp-snooping/) |
| 2 | Root Guard | Free choice | Prevent unexpected switch from becoming STP root | [`member-02/configurations/free-choice-root-guard/`](../../members/member-02/configurations/free-choice-root-guard/) |
| 3 | Port Security | Plan-linked | T3.2 / Control 2 - Layer 2 Security Hardening | [`member-03/configurations/plan-linked-port-security/`](../../members/member-03/configurations/plan-linked-port-security/) |
| 3 | Extended ACL - BYOD Network Isolation | Free choice | T4.2 / Control 1 - Network Segmentation | [`member-03/configurations/free-choice-extended-acl/`](../../members/member-03/configurations/free-choice-extended-acl/) |
| 4 | BPDU Guard | Plan-linked | T3.2 / rogue-switch insertion / Control 2 | [`member-04/configurations/plan-linked-bpdu-guard/`](../../members/member-04/configurations/plan-linked-bpdu-guard/) |
| 4 | OSPF MD5 Authentication | Free choice | Protect OSPF routing relationship from unauthorised updates | [`member-04/configurations/free-choice-ospf-md5/`](../../members/member-04/configurations/free-choice-ospf-md5/) |

**Important report-navigation note:** The report's responsibility table on page 2 and practical section identify all eight configurations. The table of contents omits Member 2's Root Guard and Member 4's OSPF MD5 entries, but their actual configuration sections are present on report pages 33 and 47-51. This repository follows the responsibility table and the actual practical sections.

## 7. Shared Packet Tracer baseline

The common starting topology supplied in Member 3's project ZIP is kept at [`shared/packet-tracer/NS-Base-Topology.pkt`](../../shared/packet-tracer/NS-Base-Topology.pkt). The shared baseline evidence includes:

1. Base topology diagram.
2. R-HO interface status.
3. R-BR interface status.
4. PC-HO DHCP details.
5. PC-BR DHCP details.
6. Baseline ping from PC-HO to PC-BR.
7. SW-BR port status.

The screenshots are kept once under [`shared/evidence/baseline/`](../../shared/evidence/baseline/), rather than duplicated into every member folder.

## 8. Conclusion

The report identifies structural weaknesses arising from an unsegmented network, shared remote-access credentials, decentralised accounts, limited perimeter protection and monitoring, weak physical controls, legacy systems, and unmanaged BYOD. Its thirteen-control layered plan consolidates overlapping protections while retaining additional layers where they reduce different risks.

The group selected a hybrid VPN model, RADIUS for AAA, a dual-firewall screened-subnet architecture, and IPS integrated into the NGFW. The report states that all eight hardening configurations were implemented and verified in Cisco Packet Tracer against a common head-office/branch topology. The shared repository organises the written details, commands and evidence by member so that the original work can be reviewed and extended without mixing individual contributions.

## 9. References reproduced from the submitted report

1. O. Santos and J. Stuppi, *CCNA Security 210-260 Official Cert Guide*, 1st ed. Indianapolis, IN: Cisco Press, 2015.
2. Cisco Networking Academy, *Introduction to Networks*, Cisco.
3. RIPE NCC, “YouTube Hijacking: A RIPE NCC RIS Case Study,” March 2008.
4. OWASP Foundation, *OWASP Top 10:2021 - The Ten Most Critical Web Application Security Risks*, 2021.
5. P. Ferguson and D. Senie, “Network Ingress Filtering: Defeating Denial of Service Attacks which employ IP Source Address Spoofing,” IETF RFC 2827 (BCP 38), May 2000.
6. Cybersecurity and Infrastructure Security Agency, “Threat Actors Exploit Multiple Vulnerabilities in Ivanti Connect Secure and Policy Secure Gateways,” advisory AA24-060B, February 2024.
7. Center for Internet Security, *CIS Controls Version 8*, 2023.

## 10. Source and repository notes

- The submitted PDF is preserved unchanged in this folder.
- The original PDF's Appendix I points to the earlier Member 3-only GitHub repository. The current root README and these Markdown links describe this consolidated group repository.
- The uploaded source set did not include the separate official SLIIT assignment brief or Packet Tracer files/screenshots for Members 1, 2, and 4. Their report-derived documentation and command scripts are included; their individual artifacts should be added by those members.
