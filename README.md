# network-labs

A small enterprise-style network built and verified in Cisco Packet Tracer, with the configurations, a test log, and an audit of the configs using my own Python tool,
[network-automation-toolkit](https://github.com/Ritik050105/network-automation-toolkit).

The labs follow the CCNA 200-301 fundamentals: VLANs and trunking, inter-VLAN routing, static and floating static routes, OSPF, DHCP, NAT, ACLs, SSH and port security. I built them in an intensive one-day block as practice, so this is a learning project, not production experience.

## The network

The lab as it appears in Cisco Packet Tracer, with every link up:

![topology in Packet Tracer](topology-packet-tracer.png)

A labelled diagram with ports, VLANs and subnets:

![topology diagram](topology.png)

- **R1** is the branch router. It routes between two VLANs on a trunk (router on a stick), runs DHCP, NAT and an ACL.
- **R2** and **R3** form a small core. R3 hosts a LAN with PC5.
- **SW1** and **SW2** carry VLAN 10 (Sales) and VLAN 20 (Engineering) across a trunk.
- Three router links give a main path (R1, R2, R3) and a backup (R1 to R3 directly).

Addresses, ports and cabling are in [addressing.md](addressing.md).

## What was built

| Stage | Topic | Evidence |
| --- | --- | --- |
| A | VLANs, 802.1Q trunking, inter-VLAN routing | [tests.md](tests.md) |
| B | Static, default and floating static routes, automatic failover | [tests.md](tests.md) |
| C | Single-area OSPF, neighbours, reconvergence, timer mismatch | [tests.md](tests.md) |
| D | DHCP, NAT overload, ACL, SSH-only access, password hygiene, port security | [tests.md](tests.md) |

## Config audit with my own tool

The final configurations are checked with `python -m netkit.audit`. R1 before hardening had 3 findings (no password encryption, no NTP server, no syslog host). After hardening, all five devices report 0 findings:

```console
$ python -m netkit.audit configs/R1.cfg configs/R2.cfg configs/R3.cfg configs/SW1.cfg configs/SW2.cfg
configs/R1.cfg: 0 finding(s)
configs/R2.cfg: 0 finding(s)
configs/R3.cfg: 0 finding(s)
configs/SW1.cfg: 0 finding(s)
configs/SW2.cfg: 0 finding(s)
```

The baseline in `configs/before/R1-before.cfg` shows what the tool flags.

## Faults I found and fixed along the way

- **Router cabled to the wrong switch port.** R1 was plugged into an access port (SW1 Fa0/3), so the tagged VLAN traffic was dropped and the PCs could not reach their gateway. Found with `show cdp neighbors` and `show interfaces status`, fixed by making that port a trunk.
- **Address on the wrong interface.** Several PCs had their address on a wireless or Bluetooth interface instead of FastEthernet0. Found with `ipconfig`.
- **OSPF hello timer mismatch.** Setting a different hello interval on one side dropped the neighbour with "dead timer expired". Fixed by restoring matching timers.

## Files

```
configs/            final running configurations (password hashes removed)
configs/before/     R1 before hardening, for the audit comparison
packet-tracer/      network-final.pkt, open with Cisco Packet Tracer
addressing.md       addressing plan, ports and cabling
tests.md            what I tested, the commands, and the results
topology-packet-tracer.png   screenshot from Packet Tracer
topology.png        labelled diagram
```

The lab password used in the configs was a throwaway used only in the simulation, and the hashes are removed here.

## License

MIT
