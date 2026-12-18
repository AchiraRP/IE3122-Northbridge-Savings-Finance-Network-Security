<p align="center">
  <img src="assets/github-banner.png" alt="Northbridge Savings and Finance - Network Security Upgrade" width="100%">
</p>

<h1 align="center">Northbridge Savings &amp; Finance</h1>

<h3 align="center">Network Security Upgrade | IE3122 | Group 91</h3>

<p align="center">
  <img src="https://img.shields.io/badge/SLIIT-Information%20Technology-111111?style=for-the-badge" alt="SLIIT">
  <img src="https://img.shields.io/badge/MODULE-IE3122-333333?style=for-the-badge" alt="IE3122">
  <img src="https://img.shields.io/badge/PROJECT-Network%20Security-555555?style=for-the-badge" alt="Network Security">
  <img src="https://img.shields.io/badge/GROUP-91-111111?style=for-the-badge" alt="Group 91">
</p>

<p align="center">
  <strong>Threat Modelling • Security Architecture • Network Hardening • Cisco Packet Tracer</strong>
</p>

---

## `>_` Project Overview

This repository contains the group project for **IE3122 – Network Security**, completed as part of the B.Sc. (Hons) in Information Technology programme at the Sri Lanka Institute of Information Technology (SLIIT).

The project examines the network security posture of **Northbridge Savings & Finance**, a fictional financial institution operating a head office and six branches. The organisation provides personal banking, small-business loans and digital payment services. The scenario identifies weaknesses such as a flat network, shared VPN credentials, limited access control, a lack of centralised monitoring and insufficient protection against internal and external threats.

The four-member team analysed the scenario, developed a layered security plan, evaluated mandatory security technologies and documented practical network-hardening configurations using Cisco Packet Tracer.

### Project Objectives

- Identify and analyse the security threats affecting Northbridge Savings & Finance.
- Develop individual threat models for the eight identified threats.
- Propose a consolidated, layered network security plan.
- Evaluate security technologies across four mandatory categories.
- Select suitable technologies for the proposed infrastructure.
- Implement and verify network-hardening controls in Cisco Packet Tracer.
- Document configuration commands, testing procedures and supporting evidence.

---

## `>_` Technology Stack

### Networking & Security

<p>
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1686B0?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/Cisco-IOS%20CLI-1686B0?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco IOS CLI">
  <img src="https://img.shields.io/badge/NETWORK-SECURITY-222222?style=for-the-badge" alt="Network Security">
  <img src="https://img.shields.io/badge/ACL-ACCESS%20CONTROL-444444?style=for-the-badge" alt="Access Control Lists">
  <img src="https://img.shields.io/badge/VLAN-SEGMENTATION-222222?style=for-the-badge" alt="VLAN">
  <img src="https://img.shields.io/badge/VPN-SECURE%20CONNECTIVITY-444444?style=for-the-badge" alt="VPN">
  <img src="https://img.shields.io/badge/OSPF-ROUTING-222222?style=for-the-badge" alt="OSPF">
</p>

### Development & Documentation

<p>
  <img src="https://img.shields.io/badge/MARKDOWN-DOCUMENTATION-333333?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown">
  <img src="https://img.shields.io/badge/GIT-VERSION%20CONTROL-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GITHUB-COLLABORATION-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/CLI-CONFIGURATION-333333?style=for-the-badge" alt="Command Line Interface">
</p>

**Project file formats:** `.pkt` · `.md` · `.txt` · `.png` · `.pdf`

---

## `>_` Project Scope

The assessment is organised into four main components.

| Component | Description |
|---|---|
| Threat Modelling | Identification and analysis of eight security threats. |
| Layered Security Plan | A consolidated security strategy containing 13 proposed controls. |
| Technology Evaluation | Individual proposals and group-level comparisons across four technology areas. |
| Network Hardening | Documentation and verification of eight network security configurations. |

---

## `>_` Individual Threat Modelling

Each member was assigned two threats based on the Northbridge scenario.

| Member | Threat ID | Identified Threat |
|---|---|---|
| Member 1 | T1.1 | Layer 2 ARP Spoofing |
| Member 1 | T1.2 | Layer 4 TCP SYN Flood |
| Member 2 | T2.1 | Voice Phishing (Vishing) |
| Member 2 | T2.2 | Ransomware Propagation via Legacy Systems |
| Member 3 | T3.1 | Unauthorized Remote Access via Shared VPN |
| Member 3 | T3.2 | DHCP Spoofing at Branch Offices |
| Member 4 | T4.1 | Layer 7 Attack on the Online Banking Portal |
| Member 4 | T4.2 | Malware Infection via Unmanaged Personal Devices (BYOD) |

Each threat model considers the affected assets, vulnerabilities, threat actors, exploitation methods, attack scenario, impact and risk level as described in the technical report.

---

## `>_` Combined Layered Security Plan

The group proposed 13 security controls to address the identified threats.

| No. | Security Control |
|---:|---|
| 01 | Network Segmentation (VLANs) |
| 02 | Layer 2 Security Hardening |
| 03 | Next-Generation Firewall (NGFW) |
| 04 | Web Application Firewall (WAF) |
| 05 | Centralised Logging and SIEM |
| 06 | Centralised AAA (RADIUS/TACACS+) with MFA |
| 07 | Security Awareness Training Programme |
| 08 | Documented Patch Management Policies and Procedures |
| 09 | BYOD Policy with Mobile Device Management Enforcement |
| 10 | Incident Response Plan |
| 11 | Backup Testing and Disaster Recovery Plan |
| 12 | Advanced Physical Access Control |
| 13 | Data Classification and Encryption Policy |

The controls were mapped against the identified threats and classified across administrative, technical and physical categories, as well as preventive, detective, corrective, recovery, deterrent and compensating functions.

The report also explains the group's control-minimisation approach: related controls were combined where appropriate, while overlapping controls were retained when they address different risks.

---

## `>_` Group Technology Evaluation & Selection

Each member proposed solutions for the four mandatory technology areas. The group then compared the proposals and selected the following solutions.

### Final Group Selections

| Technology Area | Selected Solution |
|---|---|
| VPN | Hybrid IPsec Site-to-Site + Separate Remote-Access VPN |
| AAA | RADIUS |
| Network Architecture | Dual Firewall – Router Before Both (Screened Subnet) |
| IDS/IPS | IPS Integrated into the NGFW |

### Individual Proposals

| Member | Network Architecture | IDS/IPS | AAA | VPN |
|---|---|---|---|---|
| Member 1 | Single Firewall Behind the Border Router | Inline IPS at the Perimeter | RADIUS for Remote Access and VPN | Site-to-Site IPsec |
| Member 2 | Dual Firewall – Screened Subnet | Detective IDS with Analyst Review | TACACS+ | SSL/TLS VPN |
| Member 3 | Single Firewall in Front of the Border Router | IPS Integrated into the NGFW | 802.1X with Centralised AAA Backend | WireGuard |
| Member 4 | Dual Firewall – Router Between the Firewalls | Evasion-Aware IPS Placement | Cloud Identity Provider (SAML/MFA) | Hybrid IPsec and Remote-Access VPN |

The report compares the alternatives based on security coverage, complexity, compatibility and operational suitability for Northbridge.

---

## `>_` Network Hardening Configurations

The technical report documents eight network-hardening configurations using Cisco IOS features and a shared Packet Tracer topology representing a head-office and branch-office environment.

### Configuration Overview

| Member | Configuration | Category | Related Threat / Objective |
|---|---|---|---|
| 01 | Dynamic ARP Inspection (DAI) | Plan-Linked | T1.1 – ARP Spoofing |
| 01 | BPDU Filter | Free Choice | T3.2 – Rogue Device Insertion / STP Protection |
| 02 | DHCP Snooping | Plan-Linked | T3.2 – DHCP Spoofing |
| 02 | Root Guard | Free Choice | T3.2 – Rogue Switch / STP Protection |
| 03 | Port Security | Plan-Linked | T3.2 – Unauthorised Device Insertion |
| 03 | Extended ACL – BYOD Network Isolation | Free Choice | T4.2 – BYOD Malware Exposure |
| 04 | BPDU Guard | Plan-Linked | T3.2 – Rogue Switch Insertion |
| 04 | OSPF MD5 Authentication | Free Choice | Routing Update Authentication |

### Member 1 – Layer 2 Security

**Plan-Linked: Dynamic ARP Inspection (DAI)**

DAI validates ARP messages using the DHCP Snooping binding table and can discard ARP packets with IP-to-MAC mappings that do not match trusted bindings.

**Free Choice: BPDU Filter**

BPDU Filter prevents BPDU transmission and reception on the configured interfaces. The report describes its use on access ports to reduce the ability of a rogue switch to influence the Spanning Tree topology.

### Member 2 – DHCP and STP Security

**Plan-Linked: DHCP Snooping**

DHCP Snooping distinguishes trusted and untrusted switch interfaces and helps prevent rogue DHCP-server messages from being accepted by clients.

**Free Choice: Root Guard**

Root Guard protects the Spanning Tree topology by preventing an unexpected switch connected through a protected interface from becoming the root bridge.

### Member 3 – Access Control and BYOD Isolation

**Plan-Linked: Port Security**

Port Security restricts an access port to authorised device MAC addresses. The documented implementation uses sticky MAC learning, a maximum of one secure MAC address and shutdown violation handling on the branch switch.

**Free Choice: Extended ACL – BYOD Network Isolation**

The Extended ACL applies a network-level access-control boundary to the BYOD VLAN, denying traffic from the BYOD subnet to the internal Head Office subnet while permitting other traffic according to the configured ACL.

### Member 4 – STP and Routing Security

**Plan-Linked: BPDU Guard**

BPDU Guard disables a protected access port when it receives a BPDU, helping prevent an unauthorised switch from influencing the Spanning Tree topology.

**Free Choice: OSPF MD5 Authentication**

OSPF message-digest authentication requires routers to use a matching key before accepting authenticated OSPF routing updates.

---

## `>_` Member Contributions

The repository separates individual contributions while keeping shared project resources in one place.

| Member | Responsibility | Practical Configurations |
|---|---|---|
| Member 1 – Vithanachchi T.K. | ARP Spoofing, TCP SYN Flood and individual technology proposals | DAI and BPDU Filter |
| Member 2 – Nimeshani R.M.S. | Vishing, Ransomware and individual technology proposals | DHCP Snooping and Root Guard |
| Member 3 – Pathiraja P.M.A.R. | Shared VPN Access, DHCP Spoofing and individual technology proposals | Port Security and Extended ACL |
| Member 4 – Sathurusinghe S.A.P.V. | Layer 7 Banking Attack, BYOD Malware and individual technology proposals | BPDU Guard and OSPF MD5 |

Member profile links can be added when each member confirms their GitHub username.

---

## `>_` Member 3 – Practical Highlights

The Member 3 directory contains the two practical configurations assigned to Member 3.

### 01. Port Security

**Objective:** Restrict unauthorised devices from using a protected branch switch access port.

| Parameter | Configuration |
|---|---|
| Switch | `SW-BR` |
| Interface | `FastEthernet0/2` |
| Maximum secure MAC addresses | `1` |
| MAC learning | Sticky |
| Violation mode | Shutdown |

**Documented verification steps:**

- Verify the Port Security configuration and interface status.
- Confirm that the legitimate PC's MAC address is learned as a sticky secure MAC.
- Connect a test rogue device with a different MAC address and generate traffic.
- Verify that the interface enters the shutdown / err-disabled state.
- Remove the rogue device, recover the port and verify legitimate connectivity.

### 02. Extended ACL – BYOD Network Isolation

**Objective:** Prevent unmanaged personal devices from directly accessing the internal Head Office network.

| Parameter | Value |
|---|---|
| VLAN | `50` |
| VLAN Name | `BYOD_GUEST` |
| BYOD Network | `192.168.50.0/24` |
| BYOD Gateway | `192.168.50.1` |
| Internal Network | `192.168.10.0/24` |
| ACL Name | `BYOD-ISOLATION` |
| ACL Direction / Interface | Inbound on `GigabitEthernet0/0.50` |

**Documented ACL rules:**

```cisco
ip access-list extended BYOD-ISOLATION
 deny ip 192.168.50.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
 exit

interface gigabitEthernet 0/0.50
 ip access-group BYOD-ISOLATION in
end
```

**Documented verification steps:**

- Test baseline connectivity from the BYOD host to the internal host before applying the ACL.
- Apply the ACL inbound on the BYOD router subinterface.
- Check the ACL hit counters using `show access-lists BYOD-ISOLATION`.
- Verify the interface ACL using `show ip interface gigabitEthernet 0/0.50`.
- Confirm that BYOD-to-internal network traffic is blocked.

The ACL provides network isolation; it does not detect or remove malware from BYOD devices.

---

## `>_` Repository Structure

```text
IE3122-Northbridge-Savings-Finance-Network-Security/
│
├── README.md
├── CONTRIBUTING.md
├── .gitignore
│
├── assets/
│   └── github-banner.png
│
├── docs/
│   ├── assignment/
│   │   └── [Original SLIIT Assignment Brief – add when available]
│   │
│   └── report/
│       ├── Northbridge_Network_Security_Technical_Report.pdf
│       └── report.md
│
├── shared/
│   ├── packet-tracer/
│   │   └── NS-Base-Topology.pkt
│   │
│   └── evidence/
│       └── baseline/
│
└── members/
    ├── README.md
    ├── member-01/
    ├── member-02/
    ├── member-03/
    └── member-04/
```

Each member's configuration folders are intended to contain the configuration documentation, Cisco IOS command files, practical logs, Packet Tracer files and evidence screenshots relevant to that member's work.

---

## `>_` Documentation & Evidence

The repository is intended to hold the consolidated technical report, individual member documentation, shared Packet Tracer resources and configuration evidence.

Configuration documentation records:

- The objective of each security mechanism.
- The threat or security weakness addressed.
- The implementation environment and relevant interfaces.
- Cisco IOS configuration commands.
- Verification and testing procedures.
- Practical results and supporting screenshots.

Evidence and simulation files should be added to the relevant member's configuration directory. Shared baseline topology files and baseline screenshots belong under `shared/`.

---

## `>_` Getting Started

### Requirements

- Cisco Packet Tracer
- Git
- A GitHub account

### Clone the Repository

```bash
git clone https://github.com/AchiraRP/IE3122-Northbridge-Savings-Finance-Network-Security.git
```

### Navigate to the Project

```bash
cd IE3122-Northbridge-Savings-Finance-Network-Security
```

### Explore the Project

1. Open `docs/report/` to review the group technical report.
2. Open `shared/packet-tracer/` to access the common network topology.
3. Navigate to `shared/evidence/baseline/` to review baseline screenshots.
4. Navigate to `members/` to explore individual contributions.
5. Open each configuration folder to review commands, practical logs and verification evidence.

---

## `>_` Collaboration & Contributions

This is a collaborative academic project developed by four undergraduate students.

Each member should maintain their work within their assigned directory. Before submitting changes, contributors should pull the latest changes from the shared repository and follow the existing directory structure.

For branch naming conventions, contribution procedures and documentation expectations, refer to [`CONTRIBUTING.md`](CONTRIBUTING.md).

Contributions should include relevant documentation and genuine verification evidence. Do not add credentials, private keys, passwords or other sensitive information to the repository.

---

## `>_` References

The following references are listed in the submitted group technical report:

1. O. Santos and J. Stuppi, *CCNA Security 210-260 Official Cert Guide*, 1st ed. Indianapolis, IN: Cisco Press, 2015.
2. Cisco Networking Academy, *Introduction to Networks*.
3. RIPE NCC, *YouTube Hijacking: A RIPE NCC RIS Case Study*, March 2008.
4. OWASP Foundation, *OWASP Top 10: 2021 – The Ten Most Critical Web Application Security Risks*, 2021.
5. P. Ferguson and D. Senie, *Network Ingress Filtering: Defeating Denial of Service Attacks Which Employ IP Source Address Spoofing*, IETF RFC 2827 (BCP 38), May 2000.
6. Cybersecurity and Infrastructure Security Agency (CISA), *Threat Actors Exploit Multiple Vulnerabilities in Ivanti Connect Secure and Policy Secure Gateways*, Advisory AA24-060B, February 2024.
7. Center for Internet Security (CIS), *CIS Controls Version 8*, 2023.

---

## `>_` Academic Project Information

<p align="center">
  <img src="https://img.shields.io/badge/INSTITUTION-SLIIT-222222?style=flat-square" alt="SLIIT">
  <img src="https://img.shields.io/badge/PROGRAMME-BSc%20(Hons)%20in%20IT-444444?style=flat-square" alt="BSc IT">
  <img src="https://img.shields.io/badge/MODULE-IE3122-222222?style=flat-square" alt="IE3122">
  <img src="https://img.shields.io/badge/GROUP-91-444444?style=flat-square" alt="Group 91">
</p>

**Project:** Northbridge Savings & Finance – Network Security Upgrade  
**Module:** IE3122 – Network Security  
**Institution:** Sri Lanka Institute of Information Technology (SLIIT)  
**Programme:** B.Sc. (Hons) in Information Technology  
**Team:** Four-member IT Security Assessment Group

---

<p align="center">
  <strong>SECURE THE NETWORK. PROTECT THE DATA. BUILD RESILIENCE.</strong>
</p>

<p align="center">
  <code>[ NORTHBRIDGE NETWORK SECURITY PROJECT ]</code>
</p>
