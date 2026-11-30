# Test log

What I tested, with the command or action and the result I observed in Packet Tracer.

## Stage A: VLANs, trunking, inter-VLAN routing

| Test | Command or action | Result |
| --- | --- | --- |
| PC reaches its gateway | `ping 192.168.10.1` from PC1 | 4 of 4 replies after the fixes below |
| Trunk to the router | `show interfaces trunk` on SW1 | Fa0/3 and Gig0/1 trunking, VLANs 1, 10 and 20 active |
| Switch learns the router | `show mac address-table` on SW1 | R1's MAC learned on Fa0/3 in VLANs 1, 10 and 20 |

### Stage A drills (break it, then fix it)

| Drill | What I did | Result |
| --- | --- | --- |
| Native VLAN mismatch | set `switchport trunk native vlan 99` on SW2 Gi0/1 so the two ends of the trunk disagree, then restored it with `no switchport trunk native vlan` | completed and restored; SW2 `show interfaces trunk` shows native VLAN 1 on Gig0/1 again |
| Wrong VLAN on an access port | moved SW1 Fa0/1 (PC1) into VLAN 20, tested connectivity, found it with `show vlan brief`, then put it back in VLAN 10 | completed and restored; SW1 `show vlan brief` lists Fa0/1 in VLAN 10 (SALES) |

**Fault found:** R1 was cabled to SW1 Fa0/3, an access port in VLAN 1, so VLAN 10 and 20 traffic never reached it. Diagnosed with `show cdp neighbors` and `show interfaces status`; fixed with `switchport mode trunk` on Fa0/3.

**Fault found:** the PCs' addresses were set on a wireless or Bluetooth interface, not FastEthernet0 (`ipconfig` showed 0.0.0.0 on FastEthernet0). Fixed by configuring FastEthernet0.

## Stage B: static, default and floating static routes

| Test | Command or action | Result |
| --- | --- | --- |
| Main route installed | `show ip route static` on R1 | `S 192.168.3.0/24 [1/0] via 10.0.12.2` |
| End to end | `ping -t 192.168.3.10` from PC1 | replies with TTL 125 (three routers: R1, R2, R3) |
| Failover | shut R2's two interfaces during the ping | R1 route became `S 192.168.3.0/24 [5/0] via 10.0.13.2`; replies continued with TTL 126; 1 of 167 pings lost |
| Restore | `no shutdown` on R2 | link lights green again |

## Stage C: OSPF

| Test | Command or action | Result |
| --- | --- | --- |
| Neighbours | `show ip ospf neighbor` on R1 | 2.2.2.2 and 3.3.3.3 both FULL |
| Routes | `show ip route ospf` on R1 | `O 192.168.3.0/24 [110/2] via 10.0.13.2`; `10.0.23.0/30` has two equal-cost paths |
| Protocol settings | `show ip protocols` on R1 | OSPF 1, router ID 1.1.1.1, four networks, both LAN subinterfaces passive |
| Path | `ping 192.168.3.10`, `tracert 192.168.3.10` from PC1 | TTL 126; hops 192.168.10.1, 10.0.13.2, 192.168.3.10 |
| Link change | R1 g0/1 shut and restored | neighbour 2.2.2.2 went down ("Interface down or detached") and re-formed to FULL |
| Reconvergence | long-running `ping -t 192.168.3.10` from PC1 across link changes | 416 of 437 replies, TTL moving between 125 and 126, with a short "Destination host unreachable" from R1 while OSPF reconverged |
| Timer mismatch drill | `ip ospf hello-interval 5` on R1 g0/1 | neighbour dropped with "Dead timer expired"; fixed with `no ip ospf hello-interval`, neighbour back to FULL about 40 seconds later |

## Stage D: services and security

| Test | Command or action | Result |
| --- | --- | --- |
| DHCP | `ipconfig` on PC1 to PC4 | PC1 .10, PC3 .11 (Sales); PC2 .74, PC4 .75 (Engineering); correct gateways and DNS 8.8.8.8 |
| ACL blocks Engineering to Sales | ping from PC2 to the Sales subnet | "Destination host unreachable" from 192.168.10.65; ACL counters 4 deny, 8 permit |
| Engineering reaches the rest | `ping 192.168.3.1` from PC2 | 4 of 4 replies |
| NAT overload | `show ip nat translations` on R1 during a ping to PC5 | 192.168.10.10 translated to 10.0.12.1 for each ICMP session; NAT access list matched 24 times |
| SSH enabled | `show ip ssh` | "SSH Enabled - version 2.0" on R1, R2, R3, SW1 and SW2 |
| SSH login | `ssh -l admin 192.168.10.1` from PC1 | asked for the password and opened the R1 prompt |
| Telnet refused | `telnet 192.168.10.1` | connection closed by foreign host (VTY lines accept SSH only) |
| Port security | configuration on SW1 Fa0/1 and Fa0/2 | maximum 2 MAC addresses, violation restrict, sticky learning; PC1's MAC learned on Fa0/1 |

**Notes**
- The ACL is stateless, so a ping from Sales to Engineering also fails: the reply travels from Engineering to Sales and is blocked.
- Replies from PC5 alternate between two TTL values because NAT makes R1's outside address 10.0.12.1, which R3 can reach over two equal-cost paths.

## Config audit (my netkit tool)

| Config | Findings |
| --- | --- |
| `configs/before/R1-before.cfg` | 3: AUD101 (no password encryption), AUD102 (no NTP server), AUD103 (no syslog host) |
| `configs/R1.cfg`, `R2.cfg`, `R3.cfg`, `SW1.cfg`, `SW2.cfg` | 0 findings each |
