# Broadcast Domains

**This chapter covers the following topics:**

- What a broadcast domain is and why it matters
- Proving that a router stops broadcasts
- Limited broadcast and directed broadcast
- Counting broadcast domains and collision domains

A **broadcast domain** is the set of devices that receive each other's broadcast frames. Every ARP request, DHCP discover and similar broadcast reaches every device in the domain. Switches extend a broadcast domain; routers end it. This chapter proves where the boundary is in this lab.

![Figure 10-1  Two broadcast domains and five collision domains](../images/fig-10-00.png)

*Figure 10-1  Two broadcast domains and five collision domains*

## 10.1 A broadcast inside LAN A

PC2 cleared its ARP cache and pinged its gateway, so it had to send an ARP request to the broadcast address. Two captures watched PC1's cable (same LAN) and PC3's cable (other LAN).

**Example 10-1  Generating an ARP broadcast from PC2**

```text
PC2> clear arp
PC2> ping 192.168.10.1 -c 1
```

![Figure 10-2  PC2's ping, which starts with an ARP broadcast](../images/fig-10-01.png)

*Figure 10-2  PC2's ping, which starts with an ARP broadcast*

![Figure 10-3  PC1's cable (left) receives PC2's broadcast; PC3's cable (right) receives nothing](../images/fig-10-02.png)

*Figure 10-3  PC1's cable (left) receives PC2's broadcast; PC3's cable (right) receives nothing*

SW1 flooded the broadcast to every port in LAN A, including PC1's port and R1's Gi0/0. R1 processed it (it was asking for R1's address) but did **not** forward it to LAN B. PC3's cable carried nothing.

> **KEY TOPIC  ·  Routers stop broadcasts**
>
> A switch floods a broadcast out of every port in the VLAN. A router never forwards a Layer 2 broadcast to another interface. **Each router interface is the edge of a broadcast domain.**

## 10.2 The limited broadcast: 255.255.255.255

**Example 10-2  R1 pings the limited broadcast address**

```text
R1# ping 255.255.255.255 repeat 1
```

![Figure 10-4  R1 sends one echo to 255.255.255.255 and receives no reply](../images/fig-10-03.png)

*Figure 10-4  R1 sends one echo to 255.255.255.255 and receives no reply*

![Figure 10-5  The echo leaves both interfaces: from 192.168.10.1 into LAN A and from 192.168.20.1 into LAN B](../images/fig-10-04.png)

*Figure 10-5  The echo leaves both interfaces: from 192.168.10.1 into LAN A and from 192.168.20.1 into LAN B*

**255.255.255.255** is the **limited broadcast** address: "everyone on this network". R1 sent its own echo out of **both** interfaces, each with that interface's source address and the destination MAC ff:ff:ff:ff:ff:ff. This is not forwarding: R1 created a separate packet for each of its own networks. A limited broadcast is never routed.

No host replied, so R1 printed a single dot (a timeout). Many operating systems ignore echo requests sent to a broadcast address to prevent abuse (for example, Linux by default), and VPCS behaves the same way.

> **Note**
>
> The echo frames are 114 bytes: Cisco IOS sends 100-byte IP packets by default and fills the data with the repeating pattern **abcd**, which you can see in the hex pane.

## 10.3 The directed broadcast: 192.168.10.255

A **directed broadcast** is the broadcast address of a **specific remote network**, for example 192.168.10.255 for LAN A. Unlike a limited broadcast, it can be routed towards that network. Can PC3, in LAN B, broadcast into LAN A?

**Example 10-3  PC3 pings LAN A's broadcast address**

```text
PC3> ping 192.168.10.255 -c 2
R1# show ip interface gigabitEthernet0/0 | include broadcast
```

![Figure 10-6  The replies come from 192.168.20.1: R1 itself answered](../images/fig-10-05.png)

*Figure 10-6  The replies come from 192.168.20.1: R1 itself answered*

![Figure 10-7  PC3's cable shows the requests and R1's replies; PC1's cable shows nothing new](../images/fig-10-06.png)

*Figure 10-7  PC3's cable shows the requests and R1's replies; PC1's cable shows nothing new*

![Figure 10-8  Directed broadcast forwarding is disabled on Gi0/0](../images/fig-10-07.png)

*Figure 10-8  Directed broadcast forwarding is disabled on Gi0/0*

| Observation | Meaning |
|---|---|
| PC1's cable received nothing | R1 did not forward the directed broadcast into LAN A |
| Directed broadcast forwarding is disabled | The default since Cisco IOS 12.0 (no ip directed-broadcast) |
| Replies came from 192.168.20.1 (R1) | 192.168.10.255 is the broadcast address of a network R1 is connected to, so R1 accepted the packet itself and answered, using the address of the interface that sent the reply |

> **Security: the Smurf attack**
>
> If directed broadcast forwarding were enabled, an attacker could send one ping to 192.168.10.255 with a forged source address. Every host in LAN A would reply to the victim at the same time, multiplying the attack. This is why directed broadcasts are disabled by default. Leave **no ip directed-broadcast** in place unless a specific service, such as Wake-on-LAN, requires it.

## 10.4 Counting the domains

| Domain | Bounded by | Count in this lab | Why |
|---|---|---|---|
| Broadcast domain | Router interfaces (and VLANs) | 2 | LAN A and LAN B; R1 separates them |
| Collision domain | Each switch or router port (full duplex) | 5 | One per link: PC1–SW1, PC2–SW1, SW1–R1, R1–SW2, SW2–PC3 |

A **collision domain** is a segment where two devices can transmit at the same time and their signals collide. On a **hub**, all ports share one collision domain. On a **switch**, every port is its own collision domain. On a **full-duplex** link, both sides can send at the same time on separate wire pairs, so collisions cannot happen at all; CSMA/CD is switched off. The counting rule for exams is simple: **count the links**.

| Device | Breaks collision domains? | Breaks broadcast domains? |
|---|---|---|
| Hub (Layer 1) | No | No |
| Switch (Layer 2) | Yes, every port | No (only VLANs do) |
| Router (Layer 3) | Yes, every port | Yes, every interface |

> **Why it matters in real networks**
>
> Every broadcast interrupts every device in the domain. A broadcast domain with thousands of hosts wastes bandwidth and CPU, and a broadcast storm caused by a loop can stop the whole domain. Engineers keep broadcast domains small with routers and **VLANs**: each VLAN is a separate broadcast domain, even on the same switch.

## 10.5 Common mistakes

| Mistake | Correct understanding |
|---|---|
| Thinking a switch stops broadcasts | A switch floods them; only routers (and VLANs) separate broadcast domains |
| Thinking a router forwards 255.255.255.255 | Never; it can only send its own copy out of each interface |
| Confusing limited and directed broadcasts | Limited = 255.255.255.255 (this network only). Directed = a specific network's broadcast address, which can be routed if allowed |
| Enabling ip directed-broadcast without a reason | It enables Smurf amplification attacks |
| Counting collision domains by devices | Count links: each switch or router port is one collision domain |

## 10.6 Check your understanding

1. Why did PC2's ARP broadcast appear on PC1's cable but not on PC3's?
2. R1's ping to 255.255.255.255 appeared on both LANs. Did R1 forward a broadcast? Explain.
3. What is the difference between a limited broadcast and a directed broadcast? Give an example of each from this lab.
4. Why did PC3 receive replies from 192.168.20.1 when it pinged 192.168.10.255?
5. Describe a Smurf attack and the default setting that prevents it.
6. How many broadcast domains and collision domains would this lab have if SW1 were replaced by a hub?

---

[← The Packet Walk](09-the-packet-walk.md) · [Contents](../README.md#contents) · [Troubleshooting Scenarios →](11-troubleshooting-tickets.md)
