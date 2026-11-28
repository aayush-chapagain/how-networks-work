# Lab Introduction

**This chapter covers the following topics:**

- What this lab teaches and why it matters
- The scenario and the network you will build
- How the guide is organised
- Prerequisites and time required

## 1.1 Purpose of the lab

Every network engineer must be able to explain what happens when one computer talks to another. This lab makes that process visible. You build two small LANs joined by a router, configure every device from blank, and then observe Layers 1, 2 and 3 working on real Cisco IOS software.

By the end of the lab you will have seen, on your own devices, how a switch learns MAC addresses, how a host uses ARP to find its gateway, how a router forwards packets between networks, and why MAC addresses change at every router while IP addresses stay the same.

## 1.2 Learning objectives

After completing this lab, you will be able to:

1. Build and document a two-LAN routed topology in PNETLab.
2. Configure hostnames, interface descriptions and IPv4 addresses on Cisco routers, switches and hosts.
3. Verify the physical and data link layers with show commands and log messages.
4. Explain how a switch learns, forwards, filters and floods frames.
5. Identify background control-plane traffic such as Ethernet keepalives, CDP and Spanning Tree.
6. Explain ARP, including gratuitous ARP and cache refresh.
7. Prove that MAC addresses change at every hop while IP addresses do not.
8. Identify broadcast domain boundaries.
9. Troubleshoot a fault from evidence and evaluate an AI assistant's recommendation.

## 1.3 Scenario

**Himalaya Traders** is a small company in Butwal, Nepal. It has two departments on separate subnets: Sales on LAN A and Accounts on LAN B. The office router, R1, connects the two LANs. You are the network engineer responsible for building the network, proving that it works, and documenting it for the team.

## 1.4 How this guide is organised

| Chapter | Topic | OSI layer |
|---|---|---|
| 2 | Building the topology | — |
| 3 | Initial configuration and IP addressing | 1–3 |
| 4 | Verifying the physical layer | 1 |
| 5 | Switching and MAC address learning | 2 |
| 6 | Background control-plane traffic | 2–3 |
| 7 | ARP: connecting Layer 3 to Layer 2 | 2–3 |
| 8 | Routing between networks | 3 |
| 9 | The packet walk: MAC addresses change, IP addresses stay | 2–3 |
| 10 | Broadcast domains | 2–3 |
| 11 | Troubleshooting scenarios | 1–3 |
| 12–13 | Common mistakes, FAQ and review questions | All |

## 1.5 Prerequisites and time

| Item | Requirement |
|---|---|
| Knowledge | Basic Cisco IOS navigation (user EXEC, privileged EXEC, global configuration modes) and IPv4 dotted-decimal notation |
| Software | PNETLab with Cisco IOSv, Cisco IOSvL2 and VPCS images; Wireshark for packet capture |
| Time | 90–120 minutes for the full lab |
| Exam relevance | CCNA 200-301 v2.0 topics 1.1, 1.6, 2.3, 2.4 and 3.1; foundation knowledge for CCST Networking |

---

[Contents](../README.md#contents) · [Building the Topology →](02-building-the-topology.md)
