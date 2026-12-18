# Member 3 - Threat models

Source: submitted IE3122 technical report, pages 10-11.

## T3.1 - Unauthorized Remote Access via Shared VPN

| Threat-model field | Report-derived details |
|---|---|
| Asset | Head-office internal systems and the customer database. |
| Vulnerability | A single shared VPN account is used by remote staff and contractors. There is no MFA and no reliable way to identify who accessed systems remotely at a given time. |
| Threat | An external attacker who has obtained the shared VPN account, or a disgruntled former IT contractor who still has access to it. |
| Exploit | Shared VPN credentials are not tied to one individual and have no MFA to verify that the connecting person is legitimate. |
| Attack | The attacker connects using the shared credentials and receives the same network access as legitimate remote staff or contractors. From that foothold, the attacker can perform reconnaissance on the flat, unsegmented network to locate the core banking database and other systems. |
| Impact | The attacker may access the customer database and other internal systems, or use the foothold for data extraction or ransomware deployment. Shared credentials prevent reliable auditing of who accessed the systems, making detection and containment difficult. |
| Risk | **High.** The report considers credential leakage or misuse highly plausible because VPN account sharing is common at Northbridge and there is no individual accountability. |

### Relevant controls

The group maps T3.1 to Network Segmentation (Control 1), Centralised Logging/SIEM (Control 5), and Centralised AAA with MFA (Control 6). The adopted VPN decision is a hybrid architecture with a separate remote-access service; the adopted AAA selection is RADIUS.

## T3.2 - DHCP Spoofing at Branch Offices

| Threat-model field | Report-derived details |
|---|---|
| Asset | Branch offices and their dedicated connections back to head office. |
| Vulnerability | Branch offices have minimal physical security. Back-office network equipment may be physically accessible and switch cabinets may be left unlocked. The report considers it possible that DHCP Snooping and other Layer 2 protections are absent. |
| Threat | An intruder posing as a visitor or maintenance worker who takes advantage of weak physical security and access control. |
| Exploit | DHCP clients accept an IP address and default gateway from whichever server replies first. An attacker can use DHCP starvation to exhaust the legitimate server's address pool. |
| Attack | The attacker floods the legitimate DHCP server with spoofed lease requests, then connects a rogue DHCP server. Once the legitimate server cannot respond, clients may receive leases and gateway settings from the rogue server. |
| Impact | A client accepting the rogue lease may route traffic through the attacker's device, enabling monitoring of sensitive transactions or disruption of traffic to head office. |
| Risk | **Medium.** Physical access is required, reducing likelihood, but a successful attack could expose point-of-service transactions or disrupt the branch-to-head-office connection. |

### Relevant controls and practical mapping

The group maps T3.2 to Network Segmentation (Control 1), Layer 2 Security Hardening (Control 2), and Advanced Physical Access Control (Control 12). Member 3's Port Security configuration complements DHCP Snooping by restricting which MAC address may use a protected access port. Port Security is not the direct rogue-DHCP-server validation mechanism; DHCP Snooping is.
