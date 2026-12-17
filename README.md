# Secure Corporate Network Infrastructure

**Author:** Stanley Homes | **Platform:** Cisco Packet Tracer | **Completed:** December 2026

## Project overview
A simulated small corporate network with 11 devices, five VLANs and three departments (IT, HR and Finance). The project integrates switching, routing, centralized services, edge connectivity and network security. It is a personal lab, not a production deployment.

## Network Topology

![Secure Corporate Network Topology](Network-Topology.png)

The topology consists of 11 devices, five VLANs, three corporate departments, centralized DHCP/DNS services, and simulated internet connectivity through an ISP router.

## Topology
Two Cisco 2911 routers, one Cisco 2960 switch, six employee PCs, one internal DHCP/DNS server and one external HTTP server. CORP-R1 provides router-on-a-stick routing and PAT; ISP-R1 represents an external network.

## Technologies implemented
- VLAN segmentation and IEEE 802.1Q trunking
- Inter-VLAN routing, static default routing and IPv4 addressing
- Centralized DHCP, DHCP relay and DNS
- NAT overload (PAT) for employee subnets
- Extended departmental ACLs and standard VTY ACLs
- Sticky MAC port security, DHCP snooping and unused-port hardening
- Management SVI and SSHv2 remote access

## Security policy
| Source | Destination | Policy |
|---|---|---|
| HR | IT / Finance | Deny |
| Finance | IT / HR | Deny |
| Employees | DHCP / DNS and external web server | Allow |
| IT | Router and switch SSH | Allow |
| HR / Finance | Router and switch SSH | Deny |
| Untrusted ports | DHCP server responses | Drop |

The departmental ACLs are stateless; replies from HR or Finance to IT are also blocked by the current rules. VTY restrictions protect management sessions, not all traffic to the management VLAN. NAT is limited to employee VLANs.

## Validation
The lab was reported working after final testing. Supporting evidence can be collected using `show vlan brief`, `show interfaces trunk`, `show ip route`, `show ip nat translations`, `show access-lists`, `show port-security`, `show ip dhcp snooping binding`, and SSH connection tests. Add actual screenshots and the sanitized Packet Tracer file to this repository before presenting it as a fully documented portfolio.

## Network Verification

The following verification results demonstrate the implemented networking and security features.

| Technology | Verification Evidence |
|---|---|
| Routing | [View](Network-Verification/verification/Routing-Table.png) |
| NAT/PAT | [View](Network-Verification/verification/NAT-Translations.png) |
| ACLs | [View](Network-Verification/verification/ACL-Verification.png) |
| SSH | [View](Network-Verification/verification/SSH-Verification.png) |
| VLANs | [View](Network-Verification/verification/VLAN-Configuration.png) |
| Trunking | [View](Network-Verification/verification/Trunk-Verification.png) |
| Port Security | [View](Network-Verification/verification/Port-Security.png) |
| DHCP Snooping | [View](Network-Verification/verification/DHCP-Snooping.png) |

[View all verification screenshots](Network-Verification/verification/)


## Device Configurations

| Device | Role | Configuration |
|---|---|---|
| CORP-R1 | Routing, NAT/PAT and ACLs | [View Configuration](configurations/CORP-R1.txt) |
| CORP-SW1 | Switching and Layer 2 Security | [View Configuration](configurations/CORP-SW1.txt) |
| ISP-R1 | Simulated ISP Connectivity | [View Configuration](configurations/ISP-R1.txt) |

Configuration files have been sanitized to remove credentials.

## Documentation
- [IP addressing plan](IP-Addressing.md)
- [Troubleshooting notes](Troubleshooting.md)

## Design limitations and future improvements
The corporate router and switch are single points of failure. The simulated ISP does not represent a real internet connection. Future improvements include redundant gateways, dynamic routing, stateful firewall policies and tighter management-plane segmentation.


