# The Packet Walk

**This chapter covers the following topics:**

- Capturing one packet on both sides of a router
- Which fields a router rewrites, and which it never touches
- Why the IPv4 header checksum changes
- The complete journey of a ping, hop by hop

**MAC addresses change at every router; IP addresses stay the same.**

Every earlier chapter prepared for this one. Chapter 5 showed that a switch never changes a frame. Chapter 7 showed that a host sends a remote packet to its gateway's MAC address. Chapter 8 showed that a router uses a ready-made Ethernet header for the next hop. This chapter puts these facts together and proves the most important rule in networking with one ping, captured on both sides of R1.

![Figure 9-1  The same echo request before and after R1](../images/fig-09-00.png)

*Figure 9-1  The same echo request before and after R1*

## 9.1 Method

1. Start two captures at the same time: one on the SW1–R1 link (LAN A) and one on the R1–SW2 link (LAN B).
2. From PC1, send exactly one ping to PC3.
3. In both Wireshark windows, apply the filter **icmp**.
4. Open the echo request in each window and compare every field. Repeat for the echo reply.

**Example 9-1  One ping from PC1 to PC3**

```text
PC1> ping 192.168.20.11 -c 1
```

![Figure 9-2  The ping succeeds with ttl=63](../images/fig-09-01.png)

*Figure 9-2  The ping succeeds with ttl=63*

![Figure 9-3  The same request and reply captured on LAN A (left) and LAN B (right)](../images/fig-09-02.png)

*Figure 9-3  The same request and reply captured on LAN A (left) and LAN B (right)*

## 9.2 The echo request

![Figure 9-4  The echo request on LAN A (left) and LAN B (right): IP addresses equal, TTL and checksum different](../images/fig-09-06.png)

*Figure 9-4  The echo request on LAN A (left) and LAN B (right): IP addresses equal, TTL and checksum different*

![Figure 9-5  The raw bytes: the first 12 bytes (MAC addresses), the TTL and the checksum differ](../images/fig-09-03.png)

*Figure 9-5  The raw bytes: the first 12 bytes (MAC addresses), the TTL and the checksum differ*

| Field | LAN A (PC1 → R1) | LAN B (R1 → PC3) | Changed? |
|---|---|---|---|
| Source MAC | 00:50:79:66:00:04 (PC1) | 50:3b:b6:00:01:01 (R1 Gi0/1) | Yes |
| Destination MAC | 50:3b:b6:00:01:00 (R1 Gi0/0) | 00:50:79:66:00:06 (PC3) | Yes |
| Source IP | 192.168.10.11 | 192.168.10.11 | No |
| Destination IP | 192.168.20.11 | 192.168.20.11 | No |
| TTL | 64 | 63 | Yes, −1 |
| Header checksum | 0xdb42 | 0xdc42 | Yes, recalculated |
| Total length / Identification | 84 / 0x0000 | 84 / 0x0000 | No |
| ICMP id / sequence / data | 0x5756 / 1 / 56 bytes | 0x5756 / 1 / 56 bytes | No |

## 9.3 The echo reply

![Figure 9-6  The echo reply on LAN A (left) and LAN B (right)](../images/fig-09-05.png)

*Figure 9-6  The echo reply on LAN A (left) and LAN B (right)*

![Figure 9-7  The reply's Ethernet headers (highlighted): new MAC addresses on each side](../images/fig-09-04.png)

*Figure 9-7  The reply's Ethernet headers (highlighted): new MAC addresses on each side*

| Field | LAN B (PC3 → R1) | LAN A (R1 → PC1) | Changed? |
|---|---|---|---|
| Source MAC | 00:50:79:66:00:06 (PC3) | 50:3b:b6:00:01:00 (R1 Gi0/0) | Yes |
| Destination MAC | 50:3b:b6:00:01:01 (R1 Gi0/1) | 00:50:79:66:00:04 (PC1) | Yes |
| Source IP | 192.168.20.11 | 192.168.20.11 | No |
| Destination IP | 192.168.10.11 | 192.168.10.11 | No |
| TTL | 64 | 63 | Yes, −1 |
| Header checksum | 0xdb42 | 0xdc42 | Yes, recalculated |

> **KEY TOPIC  ·  The rule, proven**
>
> At every router, the **MAC addresses change** and the **IP addresses stay the same** (unless NAT is used). MAC addresses carry a frame across **one link**; IP addresses carry a packet from **source to final destination**. The router also reduces the **TTL** by 1 and recalculates the **IPv4 header checksum**.

## 9.4 Why the checksum changed

The IPv4 header checksum protects the header against errors. Every router checks it on arrival and drops the packet if it is wrong. Because R1 changed the TTL, the old checksum was no longer valid, so R1 calculated a new one.

The numbers in the capture show exactly how. The TTL is the high byte of a 16-bit word in the header (TTL and Protocol together: **40 01** on LAN A, **3f 01** on LAN B). Reducing the TTL by 1 reduces that word by 0x0100, and the one's complement checksum rises by the same amount: **0xdb42 + 0x0100 = 0xdc42**. Routers use this incremental method (RFC 1624) instead of recalculating the whole header.

> **Note**
>
> IPv6 has no header checksum. IPv6 routers reduce the Hop Limit (the IPv6 name for TTL) but do not need to recalculate anything, which makes forwarding simpler.

## 9.5 The complete journey

| Step | Device | What happens | Evidence |
|---|---|---|---|
| 1 | PC1 | 192.168.20.11 is not in 192.168.10.0/24, so the packet goes to the gateway. PC1 uses ARP to find R1 Gi0/0's MAC | Chapter 7, Figure 7-4 |
| 2 | PC1 | Builds the frame: 0050.7966.0004 → 503b.b600.0100, IP 192.168.10.11 → 192.168.20.11, TTL 64 | Figure 9-4 (left) |
| 3 | SW1 | Learns PC1's MAC on Gi0/1, forwards the frame to Gi0/0 by destination MAC. Changes nothing | Chapter 5 |
| 4 | R1 | Checks the FCS, removes the Ethernet header, finds 192.168.20.11 in the FIB (attached to Gi0/1) | Chapter 8, Figure 8-16 |
| 5 | R1 | Reduces TTL to 63, recalculates the checksum, adds the adjacency header 503b.b600.0101 → 0050.7966.0006 | Figure 9-4 (right) |
| 6 | SW2 | Forwards the frame to Gi0/1 by destination MAC. Changes nothing | Chapter 5 |
| 7 | PC3 | Accepts the frame (its own MAC), then the packet (its own IP), and sends an echo reply. The reply makes the same journey in reverse | Figure 9-6 |

> **Teaching analogy for the classroom**
>
> The IP addresses are the sender and receiver written on a parcel; they never change. The MAC addresses are the label for the current delivery van; at each depot (router) the parcel is moved to a new van with a new label.

> **Note: the two capture clocks**
>
> The two Wireshark windows start their time column at zero when each capture starts, so the times (17.137 s and 6.112 s) cannot be compared. To compare timing across links, use absolute time (View > Time Display Format) on synchronised captures.

## 9.6 Common mistakes

| Mistake | Correct understanding |
|---|---|
| Thinking a host puts the remote host's MAC in the frame | It uses the gateway's MAC; it never learns the remote MAC |
| Thinking routers change IP addresses | Only NAT changes IP addresses; normal routing does not |
| Thinking switches change MAC addresses | Switches change nothing; only routers build new frames |
| Forgetting the TTL and checksum | Every IPv4 router changes both |
| Comparing relative times in two captures | Each capture starts its own clock |

## 9.7 Check your understanding

1. On LAN A, what are the source and destination MAC addresses of PC1's echo request? On LAN B?
2. Which four fields in the echo request did R1 change, and which fields stayed the same?
3. Why did the header checksum rise from 0xdb42 to 0xdc42?
4. Which device is the only one that changes MAC addresses in this topology, and why do the switches not?
5. Which networking function would change the IP addresses, and where is it usually used?
6. Describe the journey of the echo reply from PC3 to PC1, naming the MAC addresses on each link.

---

[← Routing Between Networks](08-routing-between-networks.md) · [Contents](../README.md#contents) · [Broadcast Domains →](10-broadcast-domains.md)
