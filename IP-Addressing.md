# IP addressing plan

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |

| Device / interface | Address |
|---|---|
| Internal DHCP/DNS server | 192.168.40.10/24 |
| CORP-SW1 VLAN 99 SVI | 192.168.99.2/24 |
| CORP-R1 G0/1 | 209.165.200.1/30 |
| ISP-R1 G0/0 | 209.165.200.2/30 |
| ISP-R1 G0/1 | 203.0.113.1/24 |
| External web server | 203.0.113.10/24 |

Employee DHCP pools start at .100 in their respective /24 subnets. Each pool uses the departmental gateway and 192.168.40.10 as DNS. The corporate default route points to 209.165.200.2. These addresses are used only in the isolated simulation.
