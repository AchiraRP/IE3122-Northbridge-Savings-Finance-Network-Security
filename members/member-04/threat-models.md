# Member 4 - Threat models

Source: submitted IE3122 technical report, pages 12-13.

## T4.1 - Layer 7 Attack on the Online Banking Portal

| Threat-model field | Report-derived details |
|---|---|
| Asset | Customer financial data accessible through the online banking portal. |
| Vulnerability | Northbridge has only basic router firewall functionality and no intrusion detection/prevention at the application layer. The report treats the likely absence of a Web Application Firewall as a reasonable assumption because no dedicated security mechanisms are described. |
| Threat | An attacker targeting the public-facing web application to extract financial data. |
| Exploit | Without a WAF or application-layer IDS/IPS, malicious payloads such as SQL injection may not be inspected or filtered. |
| Attack | The attacker attempts SQL injection against login, account-search, or other inputs that may be incorporated directly into database queries. |
| Impact | If successful, the attacker may bypass application authentication and query, manipulate, or extract customer data. Even unsuccessful attempts may go unnoticed without application-layer visibility or centralised logging. |
| Risk | **High.** The portal is a high-value public target and standard packet filtering does not inspect application payloads. A compromise could expose financial data and damage customer/regulator trust. |

### Relevant controls

The group maps T4.1 to WAF (Control 4) and Centralised Logging/SIEM (Control 5).

## T4.2 - Malware Infection via Unmanaged Personal Devices (BYOD)

| Threat-model field | Report-derived details |
|---|---|
| Asset | Staff-owned personal computers and phones that can access internal systems and data. |
| Vulnerability | Staff may use personal machines and phones for work, but Northbridge has no rules or guidance for those devices. |
| Threat | An attacker distributing malware through email attachments, compromised websites, malicious downloads, infected removable media, or software vulnerabilities. |
| Exploit | Without BYOD rules, the organisation cannot consistently enforce patches, antivirus, or security configuration before personal devices are used for work. |
| Attack | A staff member's personal device is infected and then used for both personal and work purposes. Because the device is unmanaged, the infection may not be detected by organisational controls. |
| Impact | The infected device may access systems and data permitted by the employee's role and become a stepping stone for further compromise. The organisation may be unable to detect, contain, or assess the exposure. |
| Risk | **High.** Unmanaged personal devices are used for work without organisational security controls or BYOD rules, creating exposure to data theft, credential theft, and wider compromise. |

### Relevant controls

The group maps T4.2 to Network Segmentation (Control 1), Security Awareness Training (Control 7), Patch Management (Control 8), and BYOD Policy with MDM Enforcement (Control 9). Member 3's Extended ACL practical demonstrates a network-level isolation measure for a BYOD segment; it does not detect or remove malware.
