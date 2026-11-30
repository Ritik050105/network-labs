# Addressing plan, ports and cabling

## Subnets

| Network | Prefix | Purpose |
| --- | --- | --- |
| VLAN 10 Sales | 192.168.10.0/26 | Branch LAN, gateway 192.168.10.1 (R1 g0/0.10) |
| VLAN 20 Engineering | 192.168.10.64/27 | Branch LAN, gateway 192.168.10.65 (R1 g0/0.20) |
| R1 - R2 | 10.0.12.0/30 | Router link (R1 .1, R2 .2) |
| R2 - R3 | 10.0.23.0/30 | Router link (R2 .1, R3 .2) |
| R1 - R3 | 10.0.13.0/30 | Backup router link (R1 .1, R3 .2) |
| R3 LAN | 192.168.3.0/24 | R3 .1, PC5 .10 |

The two branch subnets come from a VLSM plan (50 hosts and 25 hosts) made with the subnet planner in my toolkit.

## Cabling

| From | To | Notes |
| --- | --- | --- |
| PC1 | SW1 Fa0/1 | VLAN 10 |
| PC2 | SW1 Fa0/2 | VLAN 20 |
| SW1 Gi0/1 | SW2 Gi0/1 | 802.1Q trunk |
| PC3 | SW2 Fa0/1 | VLAN 10 |
| PC4 | SW2 Fa0/2 | VLAN 20 |
| SW1 Fa0/3 | R1 g0/0 | 802.1Q trunk (router on a stick) |
| R1 g0/1 | R2 g0/0 | main path |
| R2 g0/1 | R3 g0/0 | main path |
| R1 g0/2 | R3 g0/1 | backup path |
| R3 g0/2 | PC5 | R3 LAN |

## Hosts

PC1 to PC4 get their addresses by DHCP from R1 (pools `SALES` and `ENG`). PC5 is static: 192.168.3.10/24, gateway 192.168.3.1.

## Routing

- Stage B: static routes with a floating backup (administrative distance 5).
- Stages C and D: OSPF process 1, area 0. Router IDs R1 1.1.1.1, R2 2.2.2.2, R3 3.3.3.3. LAN-facing interfaces are passive.
