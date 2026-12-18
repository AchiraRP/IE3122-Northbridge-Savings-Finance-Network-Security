# Member 4 - Individual technology proposals

Source: submitted IE3122 technical report, page 18. These are Member 4's individual proposals; the final group choices are recorded separately.

## Secure network architecture

**Proposal:** Dual firewall, router between the two.

The report describes Firewall 1 processing incoming Internet traffic before the router, the router handling routing and NAT for the DMZ, and Firewall 2 protecting the internal network. The trade-off noted is that bypassing Firewall 1 could expose the router without a firewall immediately in front of it; the report describes the arrangement as less standard and potentially requiring external support.

## IDS/IPS solution

**Proposal:** IPS with evasion-aware placement.

The report proposes placing IPS sensors close to critical hosts, such as the core database, and keeping signatures updated to counter TTL-based IDS evasion. The trade-off is additional sensors, cost, and complexity.

## AAA solution

**Proposal:** Cloud-based identity provider using SAML/MFA.

The proposal centralises identity and MFA across applications and email, addressing the scenario in which each device and application has separate local accounts. The report notes that modern SAML/OAuth federation support may be absent from legacy Northbridge systems.

## VPN solution

**Proposal:** Hybrid IPsec site-to-site plus a separate remote-access VPN.

This separates branch connectivity from employee/contractor remote access. The trade-off is managing two systems, but the report adopts this option as the final group VPN decision.

## Final group decisions for comparison

| Area | Member 4 proposal | Final group selection |
|---|---|---|
| Architecture | Dual firewall, router between them | Member 2's dual-firewall screened subnet |
| IDS/IPS | IPS with evasion-aware placement | Member 3's IPS integrated into NGFW |
| AAA | Cloud identity provider using SAML/MFA | RADIUS (Member 1 proposal) |
| VPN | Hybrid IPsec + separate remote-access VPN | Hybrid IPsec + separate remote-access VPN (Member 4 proposal) |
