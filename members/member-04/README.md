# Member 4 - Sathurusinghe S.A.P.V.

## Assigned responsibilities

- **Threat models:** T4.1 Layer 7 Attack on the Online Banking Portal; T4.2 Malware Infection via Unmanaged Personal Devices (BYOD).
- **Individual technology proposals:** dual firewall with router between the two; IPS with evasion-aware placement; cloud identity provider using SAML/MFA; hybrid IPsec site-to-site and separate remote-access VPN.
- **Practical configurations:** BPDU Guard (plan-linked) and OSPF MD5 Authentication (free choice).

## Files in this folder

- [`threat-models.md`](threat-models.md) - both report-derived threat models.
- [`technology-proposals.md`](technology-proposals.md) - Member 4's four individual proposals.
- [`configurations/plan-linked-bpdu-guard/`](configurations/plan-linked-bpdu-guard/) - BPDU Guard explanation, commands and evidence space.
- [`configurations/free-choice-ospf-md5/`](configurations/free-choice-ospf-md5/) - OSPF MD5 explanation, commands and evidence space.

The report specifies BPDU Guard on SW-BR FastEthernet0/3, and OSPF MD5 authentication on both R-HO and R-BR. Member 4's Packet Tracer file and screenshots were not supplied in the uploaded ZIP, so the practical folders are ready for Member 4 to add the actual artifacts.
