# Member 1 - Individual technology proposals

Source: submitted IE3122 technical report, page 17. The proposals below are the individual options submitted by Member 1; they are not all the final group selections.

## Secure network architecture

**Proposal:** Single firewall behind the border router.

## IDS/IPS solution

**Proposal:** Inline IPS at the perimeter.

The IPS sits directly in the traffic path so suspicious packets can be dropped in real time. The group comparison later notes that this requires continuous tuning to avoid false positives against legitimate high-volume traffic.

## AAA solution

**Proposal:** RADIUS for remote access and VPN.

The comparative section describes using centralised RADIUS to replace shared VPN credentials with individual accounts and MFA-backed logins. The report notes that RADIUS does not encrypt every field in the authentication packet.

## VPN solution

**Proposal:** Site-to-site IPsec for branch connectivity.

The report describes the benefit as an encrypted tunnel between sites, with trade-offs including configuration complexity, ongoing management burden, network overhead, and fragmentation.

## Final group decisions for comparison

| Area | Member 1 proposal | Final group selection |
|---|---|---|
| Architecture | Single firewall behind border router | Member 2's dual-firewall screened subnet |
| IDS/IPS | Inline perimeter IPS | Member 3's IPS integrated into NGFW |
| AAA | RADIUS | RADIUS (Member 1 proposal) |
| VPN | Site-to-site IPsec | Member 4's hybrid site-to-site + separate remote-access VPN |
