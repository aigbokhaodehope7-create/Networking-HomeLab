# Networking-HomeLab
# Cisco Packet Tracer Networking Labs

Hands-on networking labs built in **Cisco Packet Tracer**, taken step by step from a single switch to a segmented, routed multi-department network. Every lab has its own evidence-based technical report, written so that a beginner can reproduce it.

**Author:** Aigbokhaode Hope Imomoh, SOC Analyst Trainee, Abuja, Nigeria
**Focus:** Network fundamentals for a SOC and cybersecurity career: how traffic flows, how networks are segmented, and how that supports monitoring and defence.

---

## Lab index

| Lab | Topic | Key skills | Status | Report |
|---|---|---|---|---|
| Single-switch LAN | Three PCs on one Cisco 2960 switch, 192.168.10.0/24 | Cabling, static IPv4, ping, TTL | Completed and verified | [Report](reports/Single_Switch_LAN_Lab_Report.pdf) |
| Switch configuration and hardening | Hostname, enable secret, console password, password encryption, banner, saving config | Cisco CLI modes, device hardening, running vs startup config | Completed; two evidence items outstanding | [Report](reports/Switch_Configuration_and_Hardening_Lab_Report.pdf) |
| ARP and MAC learning | ARP cache and switch MAC address table | ARP, MAC learning, Layer 2 forwarding, `arp -a`, `show mac address-table` | Completed; simulation-mode capture outstanding | [Report](reports/ARP_and_MAC_Learning_Lab_Report.pdf) |
| Two LANs joined by a router | 192.168.10.0/24 and 192.168.20.0/24 via one router | Router interfaces, default gateways, routed ping, TTL | Completed; `tracert` and `show ip route` outstanding | [Report](reports/Two_LAN_Routing_Lab_Report.pdf) |
| Enterprise segmentation and inter-VLAN routing | Four departments on VLANs 10, 20, 30, 40; 192.168.56.0/24 split into four /26 subnets | Subnetting (FLSM), VLANs, 802.1Q trunking, router-on-a-stick | Verified through inter-VLAN routing; ACL isolation of Finance still to do | [Report](reports/Enterprise_Network_Segmentation_Inter-VLAN_Routing_Lab_Report.pdf) |

Status wording is deliberate: anything not backed by a screenshot is labelled *expected* or *missing* inside the reports, never claimed as verified.

---

## Featured lab: four-department segmentation

**Goal:** separate IT, Finance, HR and Security into their own VLANs and subnets, with a router controlling traffic between them.

| Department | VLAN | Subnet | Gateway | Switch ports |
|---|---|---|---|---|
| IT | 10 | 192.168.56.0/26 | 192.168.56.1 | Fa0/1 - Fa0/2 |
| Finance | 20 | 192.168.56.64/26 | 192.168.56.65 | Fa0/3 - Fa0/4 |
| HR | 30 | 192.168.56.128/26 | 192.168.56.129 | Fa0/5 - Fa0/6 |
| Security | 40 | 192.168.56.192/26 | 192.168.56.193 | Fa0/8 - Fa0/9 |

- Trunk (802.1Q) from switch **Fa0/7** to router **Gi0/0**, with subinterfaces `Gi0/0.10`, `.20`, `.30`, `.40`.
- Mask for all four subnets: `255.255.255.192` (/26), 62 usable hosts each.
- Verified: VLAN membership, operational trunk, four subinterfaces up/up, four connected routes, and a routed ping from IT to Finance (TTL 127, router as hop 1).

---

## Skills demonstrated

- IPv4 addressing, CIDR notation and subnetting (/24 into four /26)
- Cisco IOS CLI: modes, `show` verification, saving configuration
- Switching: MAC learning, VLANs, access ports, 802.1Q trunks
- Routing: interfaces, default gateways, subinterfaces (router-on-a-stick)
- Troubleshooting from evidence: wrong masks, shutdown interfaces, wrong CLI mode, non-operational trunks
- Security thinking: segmentation, hardening, ARP and VLAN-related attacks, access control lists
- Technical documentation: reproducible, evidence-based reports

---

## Suggested repository layout

Add one folder per lab. Names are descriptive, with no numbering or day labels, so labs can be added in any order.

```
networking-labs/
├── README.md
├── reports/                      # finished PDF reports
├── single-switch-lan/
│   ├── README.md                 # objective, topology, addressing, results, gaps
│   ├── topology.pkt              # Packet Tracer file
│   ├── configs/                  # device configs with secrets removed
│   └── screenshots/              # numbered evidence images, secrets masked
├── switch-hardening/
├── arp-and-mac-learning/
├── two-lan-routing/
└── vlan-segmentation/
```

---

## How to reproduce a lab

1. Install Cisco Packet Tracer (free through Cisco Networking Academy).
2. Open the lab's `.pkt` file, or rebuild the topology from the lab report (Chapter 4).
3. Follow Chapter 7 of the report step by step. Each step lists the device, the exact commands, what each command does, the expected output and how to confirm success.
4. Use Chapter 9 (verification) and Chapter 10 (troubleshooting) to check your work.
5. Tick the reproducibility checklist in Appendix C.

---

## Report standard (for every future lab)

Each report follows one template:

1. Executive summary
2. Introduction
3. Definitions of technical terms
4. Network design and topology
5. Addressing / subnetting explanation
6. Laboratory requirements
7. Step-by-step implementation
8. Configuration explanation
9. Testing and verification
10. Troubleshooting
11. Cybersecurity relevance
12. Results and observations (with an evidence register)
13. Lessons learned
14. Conclusion
15. Future improvements

Plus: glossary, references, and a reproducibility checklist.

**Evidence rules**

- Report only what a screenshot or command output shows.
- Label everything else *expected, not demonstrated* or *missing evidence*.
- Never claim a configuration works because a command was typed; verify with a `show` command or a test.

---

## Evidence hygiene (before anything is published)

- [ ] Mask lab passwords, secrets and password hashes in screenshots.
- [ ] Remove `enable secret`, `password` and SNMP community strings from saved configs, or replace them with `<password>`.
- [ ] Use throwaway lab passwords, never ones used anywhere real.
- [ ] Crop or retake screenshots with desktop overlays (search bars, notifications).
- [ ] Give PCs clear names (PC0 to PC7) so figures are unambiguous.

---

## Roadmap

Planned labs, in rough order. These are intentions, not completed work.

| Planned lab | What it adds |
|---|---|
| ACLs to isolate Finance | Extended ACLs, wildcard masks, before/after tests, `show access-lists` |
| Switch management and SSH | Management IP, SSH, local accounts |
| DHCP | One pool per VLAN, DHCP relay |
| Static routing | Multiple routers and routes |
| Dynamic routing | RIP, then OSPF |
| NAT and internet access | NAT/PAT, default route |
| Switch security | Port security, DHCP snooping, DAI, VLAN-hopping defences |
| Redundancy | Spanning tree, EtherChannel |
| WAN links | Serial links, PPP |
| Firewall integration | pfSense between segments |
| Monitoring and scanning | Wazuh log collection, Nessus/OpenVAS scans per VLAN |

---

## Tools and standards

Cisco Packet Tracer, Cisco IOS CLI, IEEE 802.1Q (VLAN tagging), IEEE 802.3 (Ethernet), RFC 791 (IPv4), RFC 792 (ICMP), RFC 826 (ARP), RFC 1918 (private addressing), RFC 4632 (CIDR).

---

## Related work

This networking series supports the author's wider SOC portfolio: SIEM, intrusion detection and vulnerability assessment home labs. Segmented networks like these are what those tools monitor and scan.
