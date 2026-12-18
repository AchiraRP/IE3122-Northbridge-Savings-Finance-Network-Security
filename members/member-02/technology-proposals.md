# Member 2 - Individual technology proposals

Source: submitted IE3122 technical report, page 17. These are Member 2's individual options; the selected group solution is shown separately.

## Secure network architecture

**Proposal:** Dual firewall, router before both (screened subnet).

The comparative section describes a DMZ between two firewalls, with the internal network and core database behind the second firewall. The trade-offs are higher cost and configuration complexity and the need to keep policies consistent across both firewalls.

## IDS/IPS solution

**Proposal:** Detective IDS with analyst review.

The IDS detects activity at internal boundaries and relies on human analysis. The comparison notes the response-time drawback: a fast attack may disrupt a service before an analyst has time to review it.

## AAA solution

**Proposal:** TACACS+ for administrative/contractor access.

TACACS+ provides granular command-level authorisation for administrators and contractors. Its separation of authentication, authorisation, and accounting can support restrictions such as read-only access. The report notes that it is more specialised for network-device administration than staff/customer authentication.

## VPN solution

**Proposal:** SSL/TLS VPN for remote staff and contractors.

Individual credentials replace the shared account and can be revoked for a departing or compromised user without changing other users' access. The comparison notes the ongoing work of managing individual credentials.

## Final group decisions for comparison

| Area | Member 2 proposal | Final group selection |
|---|---|---|
| Architecture | Dual-firewall screened subnet | Member 2's dual-firewall screened subnet |
| IDS/IPS | Detective IDS with analyst review | Member 3's IPS integrated into NGFW |
| AAA | TACACS+ | RADIUS (Member 1 proposal) |
| VPN | SSL/TLS remote-access VPN | Member 4's hybrid site-to-site + separate remote-access VPN |
