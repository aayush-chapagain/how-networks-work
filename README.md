# How Networks Work

**Building and proving a two-LAN routed network in PNETLab, layer by layer, with evidence from every step.**

This repository documents a hands-on networking lab I built from blank devices. Every claim in it is backed by evidence from my own lab: Cisco IOS output, log messages and Wireshark captures. It explains what happens, step by step, when one computer talks to another, from the cable up to routing between networks.

![Lab topology: two LANs joined by router R1](images/fig-02-01.png)

---

## Scenario

**Himalaya Traders** is a small company in Butwal, Nepal, with two departments on separate subnets:

| Department | LAN | Subnet | Devices |
|---|---|---|---|
| Sales | LAN A | 192.168.10.0/24 | PC1, PC2, SW1 |
| Accounts | LAN B | 192.168.20.0/24 | PC3, SW2 |

The office router **R1** connects the two LANs. As the network engineer, I built the network, proved that it works at every layer, broke it on purpose, and fixed it from evidence.

## What This Lab Proves

| # | Finding | Evidence |
|---|---|---|
| 1 | Router interfaces start shut down; switch ports start enabled | `show ip interface brief`, log messages |
| 2 | A switch learns from the **source** MAC and forwards by the **destination** MAC | MAC table + Wireshark on two cables |
| 3 | An idle network is never silent: keepalives, CDP and STP run all the time | Two-minute capture on an idle link |
| 4 | A host sends ARP for its **default gateway**, never for a remote host | ARP cache + capture |
| 5 | Routers choose routes by longest prefix match, then administrative distance | `show ip route`, `show ip cef` |
| 6 | At every router, **MAC addresses change and IP addresses stay the same** | Same packet captured on both LANs |
| 7 | Each router interface is the edge of a broadcast domain | Broadcast tests across R1 |
| 8 | Four real faults diagnosed with a five-step method | Troubleshooting tickets with cause statements |

## Contents

| Chapter | Topic | OSI layer |
|---|---|---|
| [01](docs/01-lab-introduction.md) | Lab introduction and objectives | – |
| [02](docs/02-building-the-topology.md) | Building the topology, cabling and addressing plan | – |
| [03](docs/03-initial-configuration.md) | Initial configuration and IP addressing | 1–3 |
| [04](docs/04-physical-layer.md) | Verifying the physical layer | 1 |
| [05](docs/05-switching-and-mac-learning.md) | Switching and MAC address learning | 2 |
| [06](docs/06-background-control-plane-traffic.md) | Background control-plane traffic | 2–3 |
| [07](docs/07-arp.md) | ARP: connecting Layer 3 to Layer 2 | 2–3 |
| [08](docs/08-routing-between-networks.md) | Routing between networks | 3 |
| [09](docs/09-the-packet-walk.md) | The packet walk: MAC addresses change, IP addresses stay | 2–3 |
| [10](docs/10-broadcast-domains.md) | Broadcast domains | 2–3 |
| [11](docs/11-troubleshooting-tickets.md) | Troubleshooting scenarios (four tickets) | 1–3 |
| [12](docs/12-common-mistakes-and-faq.md) | Common mistakes and FAQ | All |
| [13](docs/13-review-questions.md) | Review questions and answers | All |
| [A](docs/appendix-a-command-reference.md) | Command reference | – |
| [B](docs/appendix-b-device-configurations.md) | Final device configurations | – |

## Lab Environment

| Component | Detail |
|---|---|
| Platform | PNETLab |
| Router | R1: Cisco IOSv 15.9 |
| Switches | SW1, SW2: Cisco IOSvL2 15.2 (routing disabled, Layer 2 only) |
| Hosts | PC1, PC2, PC3: VPCS |
| Analysis | Wireshark captures on individual links |

### Addressing Plan

| Device | Interface | IPv4 address | Default gateway |
|---|---|---|---|
| R1 | Gi0/0 | 192.168.10.1/24 | – |
| R1 | Gi0/1 | 192.168.20.1/24 | – |
| PC1 | eth0 | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | eth0 | 192.168.10.12/24 | 192.168.10.1 |
| PC3 | eth0 | 192.168.20.11/24 | 192.168.20.1 |

## Repository Structure

```text
how-networks-work/
├── README.md        This page
├── docs/            One page per chapter, with commands, evidence and findings
├── images/          Screenshots from my lab (IOS output and Wireshark)
└── configs/         Final running configurations of R1, SW1 and SW2
```

## How to Use This Lab

1. Build the topology in PNETLab (or GNS3/EVE-NG) using [Chapter 02](docs/02-building-the-topology.md).
2. Configure each device by hand, following [Chapter 03](docs/03-initial-configuration.md). Do not paste the final configs.
3. Work through each chapter and compare your output with my screenshots. MAC addresses and timings will differ.
4. Try the [troubleshooting tickets](docs/11-troubleshooting-tickets.md) before reading the answers.
5. Use the files in [`configs/`](configs) only to check your work or to rebuild the lab quickly.

## Who This Is For

- Students preparing for **Cisco CCST Networking** or **CCNA 200-301 v2.0**
- Instructors who teach networking fundamentals
- Anyone who wants to see the OSI model working on real Cisco IOS software

## Author

**Aayush Chapagain** · IT Support Technician · Network and Systems Administration

GitHub: [@aayush-chapagain](https://github.com/aayush-chapagain)

If this lab helped you, give the repository a star and share it with someone learning networking.
