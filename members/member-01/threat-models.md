# Member 1 - Threat models

Source: submitted IE3122 technical report, pages 6-7.

## T1.1 - Layer 2 ARP Spoofing

| Threat-model field | Report-derived details |
|---|---|
| Asset | Customer data and internal staff credentials. |
| Vulnerability | Head-office systems, branch systems, guest Wi-Fi, and point-of-service support equipment share a flat network space without a formal segmentation strategy. |
| Threat | A financially motivated attacker who gains physical or wireless access. |
| Exploit | ARP has no built-in authentication. A host can accept unsolicited ARP replies without verifying whether the reply was requested. |
| Attack | The attacker sends unsolicited ARP replies claiming the gateway's IP address is associated with the attacker's MAC address. This creates a man-in-the-middle position from which traffic between devices and between branches and head office can be intercepted or modified. The report notes that encryption is not confirmed in the scenario and treats the lack of data classification as a reason to consider unencrypted traffic a reasonable assumption. |
| Impact | Customer financial data in transit and staff credentials may be exposed. Stolen credentials could give the attacker a foothold for wider compromise of the core infrastructure. |
| Risk | **High.** The report states that compromise of one branch or guest connection could expose the wider core infrastructure because of the flat network. |

### Relevant controls and practical mapping

The group's plan maps T1.1 to Network Segmentation (Control 1), Layer 2 Security Hardening (Control 2), Centralised Logging and SIEM (Control 5), and Data Classification and Encryption (Control 13). Member 1's plan-linked DAI configuration supports Control 2. DAI uses the DHCP Snooping binding table to validate ARP mappings.

## T1.2 - Layer 4 TCP SYN Flood

| Threat-model field | Report-derived details |
|---|---|
| Asset | The online banking portal and mobile app exposed to the public Internet. |
| Vulnerability | Northbridge has no dedicated firewall or intrusion detection/prevention capability; only basic firewall/router functionality is present on the Internet-facing router. |
| Threat | Hacktivists or extortion-driven actors seeking to disrupt digital banking services. |
| Exploit | A server allocates resources for a half-open connection when a SYN packet arrives, before the client is verified. |
| Attack | The attacker sends a large volume of SYN packets with spoofed or random source IP addresses. Half-open connection entries accumulate faster than they expire and can fill the server's connection backlog. |
| Impact | Once the backlog is full, new connection attempts, including legitimate customer connections, may be dropped. |
| Risk | **High.** The report highlights the absence of volumetric or Layer 4 filtering and centralised logging, alongside the importance of portal availability and customer/regulator trust. |

### Relevant controls

The group maps T1.2 to NGFW (Control 3) and Centralised Logging/SIEM (Control 5). The NGFW is intended to provide deep inspection and SYN-flood/DoS prevention, while SIEM supports visibility and alerting.
