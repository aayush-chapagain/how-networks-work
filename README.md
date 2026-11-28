<div align="center">

# How Networks Work

### Building and proving a two-LAN routed network, layer by layer, with evidence from every step

[![Platform](https://img.shields.io/badge/Platform-PNETLab-1f6feb?style=flat-square)](#lab-environment)
[![Cisco IOS](https://img.shields.io/badge/Cisco-IOSv%20%7C%20IOSvL2-049fd9?style=flat-square&logo=cisco&logoColor=white)](#lab-environment)
[![Wireshark](https://img.shields.io/badge/Analysis-Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)](#lab-environment)
[![CCNA](https://img.shields.io/badge/CCNA-200--301%20v2.0-0b3d91?style=flat-square)](#who-this-is-for)
[![Chapters](https://img.shields.io/badge/Chapters-13%20%2B%202%20appendices-2ea44f?style=flat-square)](#contents)
[![Licence](https://img.shields.io/badge/Licence-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square)](LICENSE.md)

<img src="images/fig-02-01.png" alt="Lab topology: two LANs joined by router R1" width="760">

*Two LANs joined by one router: every result in this repository comes from this lab.*

</div>

---

## Overview

This repository documents a networking lab I built from blank devices in PNETLab. It answers one question with evidence: **what really happens when one computer talks to another?**

Every claim is backed by output from my own lab: Cisco IOS commands, log messages and Wireshark captures taken on individual cables. The lab moves from the physical layer up to routing, then breaks the network on purpose and fixes it from evidence.

## Scenario

**Himalaya Traders** is a small company in Butwal, Nepal, with two departments on separate subnets. The office router **R1** connects them.

| Department | LAN | Subnet | Devices |
|:--|:--|:--|:--|
| Sales | LAN A | `192.168.10.0/24` | PC1, PC2, SW1 |
| Accounts | LAN B | `192.168.20.0/24` | PC3, SW2 |

## Key Findings

| | Finding | Proven with |
|:-:|:--|:--|
| 1 | Router interfaces start shut down; switch ports start enabled | `show ip interface brief`, log messages |
| 2 | A switch learns from the **source** MAC and forwards by the **destination** MAC | MAC table and captures on two cables |
| 3 | An idle network is never silent: keepalives, CDP and STP run all the time | Two-minute capture on an idle link |
| 4 | A host sends ARP for its **default gateway**, never for a remote host | ARP cache and capture |
| 5 | Routers choose routes by longest prefix match, then administrative distance | `show ip route`, `show ip cef` |
| 6 | At every router, **MAC addresses change and IP addresses stay the same** | The same packet captured on both LANs |
| 7 | Each router interface is the edge of a broadcast domain | Broadcast tests across R1 |
| 8 | Four real faults diagnosed with a five-step method | Troubleshooting tickets with cause statements |

## Contents

| No. | Chapter | Focus | OSI layer |
|:-:|:--|:--|:-:|
| 01 | [Lab Introduction](docs/01-lab-introduction.md) | Objectives, scenario, prerequisites | – |
| 02 | [Building the Topology](docs/02-building-the-topology.md) | Devices, cabling, addressing plan | – |
| 03 | [Initial Configuration](docs/03-initial-configuration.md) | Hostnames, interfaces, first ping | 1–3 |
| 04 | [Verifying the Physical Layer](docs/04-physical-layer.md) | Interface states, counters, logs | 1 |
| 05 | [Switching and MAC Learning](docs/05-switching-and-mac-learning.md) | Learn, forward, filter, flood, aging | 2 |
| 06 | [Background Control-Plane Traffic](docs/06-background-control-plane-traffic.md) | Keepalive, CDP, STP, DTP | 2–3 |
| 07 | [ARP](docs/07-arp.md) | Gateway ARP, gratuitous ARP, probes | 2–3 |
| 08 | [Routing Between Networks](docs/08-routing-between-networks.md) | Routing table, traceroute, TTL, CEF | 3 |
| 09 | [The Packet Walk](docs/09-the-packet-walk.md) | MAC and IP addresses across a router | 2–3 |
| 10 | [Broadcast Domains](docs/10-broadcast-domains.md) | Limited and directed broadcasts | 2–3 |
| 11 | [Troubleshooting Scenarios](docs/11-troubleshooting-tickets.md) | Four tickets, solved from evidence | 1–3 |
| 12 | [Common Mistakes and FAQ](docs/12-common-mistakes-and-faq.md) | Mistakes and questions in one place | All |
| 13 | [Review Questions](docs/13-review-questions.md) | Questions with an answer key | All |
| A | [Command Reference](docs/appendix-a-command-reference.md) | Every command used in the lab | – |
| B | [Final Device Configurations](docs/appendix-b-device-configurations.md) | R1, SW1, SW2 and hosts | – |

## Lab Environment

| Component | Detail |
|:--|:--|
| Platform | PNETLab |
| Router | **R1**: Cisco IOSv 15.9 |
| Switches | **SW1, SW2**: Cisco IOSvL2 15.2, routing disabled (Layer 2 only) |
| Hosts | **PC1, PC2, PC3**: VPCS |
| Analysis | Wireshark captures on individual links |

<details>
<summary><b>IPv4 addressing plan</b></summary>

| Device | Interface | IPv4 address | Default gateway |
|:--|:--|:--|:--|
| R1 | Gi0/0 | `192.168.10.1/24` | – |
| R1 | Gi0/1 | `192.168.20.1/24` | – |
| PC1 | eth0 | `192.168.10.11/24` | `192.168.10.1` |
| PC2 | eth0 | `192.168.10.12/24` | `192.168.10.1` |
| PC3 | eth0 | `192.168.20.11/24` | `192.168.20.1` |

</details>

<details>
<summary><b>Repository structure</b></summary>

```text
how-networks-work/
├── README.md        This page
├── LICENSE.md       CC BY-NC-SA 4.0
├── docs/            One page per chapter: commands, evidence and findings
├── images/          Screenshots from my lab (Cisco IOS output and Wireshark)
└── configs/         Final running configurations of R1, SW1 and SW2
```

</details>

## How to Use This Lab

1. Build the topology in PNETLab (or GNS3 / EVE-NG) using [Chapter 02](docs/02-building-the-topology.md).
2. Configure every device by hand with [Chapter 03](docs/03-initial-configuration.md). Do not paste the final configs.
3. Work through each chapter and compare your output with my screenshots. MAC addresses and timings will differ.
4. Attempt the [troubleshooting tickets](docs/11-troubleshooting-tickets.md) before reading the answers.
5. Use [`configs/`](configs) only to check your work or to rebuild the lab quickly.

## Who This Is For

- Students preparing for **Cisco CCST Networking** or **CCNA 200-301 v2.0**
- Instructors who teach networking fundamentals
- Anyone who wants to see the OSI model working on real Cisco IOS software

## Author

<table>
<tr>
<td>

**Aayush Chapagain**<br>
IT Support Technician · Network and Systems Administration · Butwal, Nepal

[![Website](https://img.shields.io/badge/Website-aayushchapagain.com-222222?style=flat-square&logo=googlechrome&logoColor=white)](https://aayushchapagain.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aauyshchapagain)
[![YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@yt.aayushchapagain)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/insta.aayushchapagain)
[![Facebook](https://img.shields.io/badge/Facebook-Follow-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/facebook.aayushchapagain)
[![GitHub](https://img.shields.io/badge/GitHub-aayush--chapagain-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/aayush-chapagain)

</td>
</tr>
</table>

## Licence

This work is licensed under [**CC BY-NC-SA 4.0**](LICENSE.md). You may share and adapt it with credit, for non-commercial use, under the same licence.

Cisco and Cisco IOS are trademarks of Cisco Systems, Inc. This project is independent and not affiliated with Cisco.

<div align="center">

**If this lab helped you, give the repository a ⭐ and share it with someone learning networking.**

</div>
