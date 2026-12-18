# Member 3 - Individual technology proposals

Source: submitted IE3122 technical report, page 18. The individual proposals below are distinct from the final group selections.

## Secure network architecture

**Proposal:** Single firewall in front of the border router.

The report's comparison says this would scrutinise traffic before it reaches the routing infrastructure and immediately protect the router, which was Northbridge's existing filtering component. The report also identifies the design as non-standard and notes that router-management traffic would be subject to the firewall policies.

## IDS/IPS solution

**Proposal:** IPS integrated into the NGFW.

Rather than purchasing a separate IPS appliance, this uses the IPS capability included in the NGFW. The trade-off noted in the report is dependence on the chosen NGFW vendor's IPS feature set.

## AAA solution

**Proposal:** 802.1X with a centralised AAA backend.

Port-based authentication on branch switches would require a device to authenticate before receiving network access. The report connects this to Threat 3.2 because it can prevent unauthorised devices from gaining access to the network. The stated drawback is the need for 802.1X-capable switches.

## VPN solution

**Proposal:** WireGuard for performance and simplicity.

The report describes WireGuard as a contemporary lightweight protocol suitable for branch and remote-access environments, with a smaller codebase, a reduced attack surface, and modern encryption defaults. The trade-off is lower universality than IPsec and potential compatibility difficulty with older branch infrastructure.

## Final group decisions for comparison

| Area | Member 3 proposal | Final group selection |
|---|---|---|
| Architecture | Single firewall in front of border router | Member 2's dual-firewall screened subnet |
| IDS/IPS | IPS integrated into NGFW | IPS integrated into NGFW (Member 3 proposal) |
| AAA | 802.1X with centralised AAA | RADIUS (Member 1 proposal) |
| VPN | WireGuard | Member 4's hybrid site-to-site + separate remote-access VPN |
