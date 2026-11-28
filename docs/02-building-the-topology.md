# Building the Topology

**This chapter covers the following topics:**

- Devices and software images used in the lab
- Physical cabling
- IPv4 addressing plan
- Preparing the devices for a clean start

## 2.1 The lab topology

The network contains one router, two switches and three hosts. LAN A (192.168.10.0/24) holds PC1, PC2 and SW1. LAN B (192.168.20.0/24) holds PC3 and SW2. R1 sits on the boundary between the two LANs, because it has one interface in each network.

![Figure 2-1  Lab topology: two LANs joined by router R1](../images/fig-02-01.png)

*Figure 2-1  Lab topology: two LANs joined by router R1*

## 2.2 Devices and images

| Node | PNETLab image | Role in the lab |
|---|---|---|
| R1 | Cisco IOSv (vIOS) | Router and default gateway for both LANs |
| SW1, SW2 | Cisco IOSvL2 (vIOS-L2) | Access switches. The image is a multilayer switch, shown with the Layer 3 switch icon; in this lab it forwards frames only |
| PC1, PC2, PC3 | VPCS (Virtual PC Simulator) | Lightweight hosts used for ping, trace and ARP tests |

## 2.3 Cabling

| Device | Interface | Connects to | Interface |
|---|---|---|---|
| PC1 | eth0 | SW1 | Gi0/1 |
| PC2 | eth0 | SW1 | Gi0/2 |
| SW1 | Gi0/0 | R1 | Gi0/0 |
| R1 | Gi0/1 | SW2 | Gi0/0 |
| PC3 | eth0 | SW2 | Gi0/1 |

## 2.4 IPv4 addressing plan

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|---|
| R1 | Gi0/0 | 192.168.10.1 | 255.255.255.0 (/24) | — |
| R1 | Gi0/1 | 192.168.20.1 | 255.255.255.0 (/24) | — |
| PC1 | eth0 | 192.168.10.11 | 255.255.255.0 (/24) | 192.168.10.1 |
| PC2 | eth0 | 192.168.10.12 | 255.255.255.0 (/24) | 192.168.10.1 |
| PC3 | eth0 | 192.168.20.11 | 255.255.255.0 (/24) | 192.168.20.1 |

> **KEY TOPIC  ·  Gateway rule**
>
> A host's default gateway is always the router interface **in the host's own subnet**. PC1 and PC2 use 192.168.10.1; PC3 uses 192.168.20.1.

## 2.5 Preparing for a clean start

The lab is configured from blank devices so that every command is typed by hand. If the nodes were used before, erase them first:

1. Stop all nodes.
2. Select all nodes, right-click and choose **Wipe**. This removes each node's saved configuration.
3. Start all nodes and wait two to three minutes for the IOSv and IOSvL2 nodes to boot.
4. Answer **no** when a Cisco device asks whether to enter the initial configuration dialog.

> **Note**
>
> PNETLab can open device consoles in the browser (HTML5) or in a native terminal. For long labs, a tabbed terminal such as MobaXterm or SecureCRT makes it easy to move between devices.

---

[← Lab Introduction](01-lab-introduction.md) · [Contents](../README.md#contents) · [Initial Configuration and IP Addressing →](03-initial-configuration.md)
