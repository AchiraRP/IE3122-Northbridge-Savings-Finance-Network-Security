# Member 2 - Threat models

Source: submitted IE3122 technical report, pages 8-9.

## T2.1 - Voice Phishing (Vishing)

| Threat-model field | Report-derived details |
|---|---|
| Asset | Northbridge staff network credentials. |
| Vulnerability | No security-awareness training programme, no incident-response process, and no enforced MFA or unique-password practice. |
| Threat | A social engineer seeking access to the internal network. |
| Exploit | The attacker bypasses normal technical safeguards by manipulating human trust and urgency. |
| Attack | An attacker impersonates IT Helpdesk by phone and urgently asks a staff member for a password to fix a supposed system issue. If obtained, the credentials can be used to log in to internal banking systems. Without MFA or centralised authentication, the bank may not distinguish the attacker from a legitimate employee. |
| Impact | The attacker may access customer data, internal email and communications, or other systems permitted by the employee's role. The report notes that the activity may go undetected without MFA and centralised logging. |
| Risk | **High.** The report cites a recent vishing attempt stopped by employee suspicion and notes that the lack of training, reporting process, incident response, MFA, and centralised logging leaves a substantial risk across 450 employees. |

### Relevant controls

The group maps T2.1 to Centralised Logging/SIEM (Control 5), Centralised AAA with MFA (Control 6), Security Awareness Training (Control 7), and the Incident Response Plan (Control 10).

## T2.2 - Ransomware Propagation via Legacy Systems

| Threat-model field | Report-derived details |
|---|---|
| Asset | The on-premises data centre at the head office. |
| Vulnerability | No formal patch-management process; several branch systems are informally known to run outdated application and operating-system versions. |
| Threat | Ransomware groups targeting mid-sized financial firms. |
| Exploit | Known operating-system vulnerabilities are used to execute arbitrary code. |
| Attack | A single compromised branch workstation becomes the starting point for ransomware propagation across the unsegmented network towards the core data centre. |
| Impact | Ransomware may reach and encrypt the core banking database, disrupting banking services across all branches and causing financial and reputational loss. |
| Risk | **High.** The report notes increased ransomware activity against similar firms, weak patching, and untested backups. Failure to restore the core database would stop operations across all branches. |

### Relevant controls

The group maps T2.2 to Network Segmentation (Control 1), NGFW (Control 3), Patch Management (Control 8), Incident Response (Control 10), and Backup Testing/Disaster Recovery (Control 11).
