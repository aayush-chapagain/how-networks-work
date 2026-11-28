# Routing Between Networks

**This chapter covers the following topics:**

- Reading the routing table
- Tracing the path with traceroute, and why traceroute can fail
- TTL as a hop counter
- What a router does when it has no route
- How a Cisco router forwards packets: CEF

A switch connects devices **inside** one network. A router connects **different** networks. It reads the destination IP address of each packet, looks it up in its routing table, and sends the packet out of the correct interface. This chapter examines R1's routing decisions with show commands, traceroute, ping and packet captures.

## 8.1 The routing table

**Example 8-1  R1's routing table**

```text
R1# show ip route
```

![Figure 8-1  Two connected (C) routes and two local (L) routes](../images/fig-08-01.png)

*Figure 8-1  Two connected (C) routes and two local (L) routes*

| Line | Meaning |
|---|---|
| Codes: L - local, C - connected, S - static, O - OSPF ... | The source of each route. The letter at the start of each route line refers to this list |
| Gateway of last resort is not set | There is no default route. Packets to unknown networks are dropped |
| 192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks | A heading: two routes inside 192.168.10.0, with two different prefix lengths (/24 and /32) |
| C 192.168.10.0/24 is directly connected, Gi0/0 | The whole LAN A network is reached directly through Gi0/0 |
| L 192.168.10.1/32 is directly connected, Gi0/0 | R1's own address on Gi0/0. Packets to it are for R1 itself |

R1 learned these four routes without any routing protocol. When an interface has an IP address and is **up/up**, IOS automatically adds a **C** route for the network and an **L** route for the interface address. If the interface goes down, both routes disappear.

**Example 8-2  Looking up one destination**

```text
R1# show ip route 192.168.20.11
```

![Figure 8-2  PC3 is reached through the connected route 192.168.20.0/24](../images/fig-08-02.png)

*Figure 8-2  PC3 is reached through the connected route 192.168.20.0/24*

The lookup shows the route R1 will use for PC3: **192.168.20.0/24**, known via **connected**, with **administrative distance 0** and **metric 0**. Administrative distance (AD) measures how much a router trusts a source of routes: lower is better, and a connected network (AD 0) is trusted most. When several routes match a destination, the router chooses the **longest prefix match**: the most specific route wins.

> **KEY TOPIC  ·  How a router chooses a route**
>
> 1. **Longest prefix match:** the most specific matching route wins.  2. If the prefixes are equal: **lowest administrative distance** (connected 0, static 1, OSPF 110).  3. If still equal: **lowest metric**.

## 8.2 Tracing the path

**Example 8-3  Tracing from PC1 to PC3**

```text
PC1> trace 192.168.20.11
```

![Figure 8-3  Two hops: R1, then PC3](../images/fig-08-03.png)

*Figure 8-3  Two hops: R1, then PC3*

### How traceroute works

Traceroute sends small test packets, called **probes**, with an increasing TTL:

1. The first probe has **TTL 1**. The first router reduces it to 0, drops it, and returns an ICMP **Time Exceeded** message. Hop 1 is now known.
2. The second probe has **TTL 2**. It passes the first router and reaches the next device.
3. This continues until the **destination** itself replies.

PC1's trace shows hop 1 = **192.168.10.1** (R1) and hop 2 = **192.168.20.11** (PC3). The path is exactly as designed.

### When traceroute shows only stars

From R1, a traceroute to PC3 showed only stars, printed as an asterisk for each probe. A star means "no answer to this probe". Yet ping from R1 to PC3 works. Why?

**Example 8-4  A limited traceroute from R1**

```text
R1# traceroute 192.168.20.11 probe 1 timeout 1 ttl 1 3
```

![Figure 8-4  R1's traceroute: no answer at any hop](../images/fig-08-04.png)

*Figure 8-4  R1's traceroute: no answer at any hop*

| Tool | Probe type | How the destination must answer |
|---|---|---|
| VPCS trace (PC1), Windows tracert | ICMP echo request | ICMP echo reply |
| Cisco IOS, Linux and macOS traceroute | UDP to a high port (33434 and up) | ICMP Port Unreachable |

To find the cause, R1's probes were captured on PC3's cable, and a ping was sent as a control test.

![Figure 8-5  Three UDP probes reach PC3; PC3 sends no reply](../images/fig-08-05.png)

*Figure 8-5  Three UDP probes reach PC3; PC3 sends no reply*

![Figure 8-6  A probe: TTL 1, protocol UDP (17), destination port 33434, no data](../images/fig-08-06.png)

*Figure 8-6  A probe: TTL 1, protocol UDP (17), destination port 33434, no data*

![Figure 8-7  The control test: R1 pings PC3 successfully](../images/fig-08-07.png)

*Figure 8-7  The control test: R1 pings PC3 successfully*

![Figure 8-8  The pings and their replies appear in the same capture](../images/fig-08-08.png)

*Figure 8-8  The pings and their replies appear in the same capture*

| Test | Sent by R1 | Reached PC3 | PC3 answered |
|---|---|---|---|
| Traceroute (UDP) | 3 probes | Yes, all 3 | No |
| Ping (ICMP) | 2 echo requests | Yes | Yes, 2 echo replies |

The probes arrived, so the path works. PC3 (VPCS) does not answer UDP probes with Port Unreachable, so R1's traceroute never receives a final answer. A normal host would answer the first probe, and the trace would show one hop. The capture also shows how Cisco traceroute works: the destination port rises by one for each probe (33434, 33435, 33436), so each answer can be matched to its probe.

> **KEY TOPIC  ·  Stars do not always mean a broken path**
>
> Before you decide that a path is broken, cross-check with ping and another tool. Firewalls often block traceroute probes or the ICMP replies, while normal traffic flows.

> **Professional habit**
>
> On production routers, limit traceroute with **probe**, **timeout** and **ttl** so that it cannot occupy the console for minutes. To stop a running traceroute, press **Ctrl+Shift+6** (the escape sequence); some browser consoles do not pass this key combination.

## 8.3 TTL as a hop counter

**Example 8-5  Pinging across R1 in both directions**

```text
PC1> ping 192.168.20.11 -c 2
PC3> ping 192.168.10.11 -c 2
```

![Figure 8-9  PC1 to PC3: ttl=63](../images/fig-08-09.png)

*Figure 8-9  PC1 to PC3: ttl=63*

![Figure 8-10  PC3 to PC1: ttl=63](../images/fig-08-10.png)

*Figure 8-10  PC3 to PC1: ttl=63*

| Ping | Routers crossed | Starting TTL | TTL received |
|---|---|---|---|
| PC1 → PC2 (Chapter 5) | 0 | 64 (VPCS) | 64 |
| PC1 → R1 (Chapter 3) | 0 | 255 (Cisco IOS) | 255 |
| PC1 → PC3 | 1 (R1) | 64 (VPCS) | 63 |
| PC3 → PC1 | 1 (R1) | 64 (VPCS) | 63 |

Each router reduces the TTL by 1 before forwarding a packet (and recalculates the IPv4 header checksum). If the TTL reaches 0, the router drops the packet. This prevents packets from circulating forever in a routing loop. If you know the starting value, the TTL tells you how many routers the packet crossed: 64 − 63 = **one router**.

## 8.4 When there is no route

**Example 8-6  Pinging a destination R1 has no route to**

```text
R1# debug ip icmp
PC1> ping 8.8.8.8 -c 2
R1# undebug all
R1# show ip route 8.8.8.8
```

![Figure 8-11  PC1 reports only timeouts](../images/fig-08-11.png)

*Figure 8-11  PC1 reports only timeouts*

![Figure 8-12  R1's debug: a host unreachable message was sent to PC1 for each packet](../images/fig-08-12.png)

*Figure 8-12  R1's debug: a host unreachable message was sent to PC1 for each packet*

![Figure 8-13  8.8.8.8 is not in R1's routing table](../images/fig-08-13.png)

*Figure 8-13  8.8.8.8 is not in R1's routing table*

PC1 sent the packets to its gateway, because 8.8.8.8 is not in its own network. R1 found no matching route and no default route, so it **dropped** each packet and sent PC1 an ICMP **Destination Unreachable** message. But PC1 printed only "Request timeout". Did the messages arrive?

![Figure 8-14  On PC1's cable: each echo request is answered by Destination unreachable from R1](../images/fig-08-14.png)

*Figure 8-14  On PC1's cable: each echo request is answered by Destination unreachable from R1*

![Figure 8-15  ICMP type 3, code 1, carrying the start of PC1's original packet](../images/fig-08-15.png)

*Figure 8-15  ICMP type 3, code 1, carrying the start of PC1's original packet*

| Field | Value | Meaning |
|---|---|---|
| Source → destination | 192.168.10.1 → 192.168.10.11 | R1 informs PC1 |
| Type / Code | 3 / 1 | Destination Unreachable / Host unreachable (the code Cisco IOS sends when it has no route) |
| Contents | IPv4 header 192.168.10.11 → 8.8.8.8, plus 8 bytes | A copy of the start of the failed packet, so the sender knows which packet failed |
| Frame size | 70 bytes | 14 Ethernet + 20 IPv4 + 8 ICMP + 20 original IPv4 header + 8 original data |

The messages arrived. This VPCS version simply does not display them. A Windows host would show "Reply from 192.168.10.1: Destination host unreachable". **What a tool displays is not always what happened on the wire.**

> **Note**
>
> To reach the internet, R1 would need a **default route** (for example **ip route 0.0.0.0 0.0.0.0** *next-hop*). The routing table would then show "Gateway of last resort is ..." and an S* route. Static and default routes are covered in their own lab.

## 8.5 How R1 forwards packets: CEF

For every packet, a router must answer two questions: **where does it go** (the routing table) and **which Ethernet header does it need** (the ARP cache). Doing both lookups in software for every packet would be too slow. **Cisco Express Forwarding (CEF)** prepares the answers in advance.

| CEF table | Built from | Contains |
|---|---|---|
| FIB (Forwarding Information Base) | The routing table | An optimised copy of every route for very fast lookups |
| Adjacency table | The ARP cache | A ready-made Layer 2 header for each next hop or directly connected host |

**Example 8-7  The FIB entry and the adjacency for PC3**

```text
R1# show ip cef 192.168.20.11
R1# show adjacency gigabitEthernet0/1 detail
```

![Figure 8-16  CEF: PC3 is attached to Gi0/1; the adjacency holds the complete 14-byte Ethernet header](../images/fig-08-16.png)

*Figure 8-16  CEF: PC3 is attached to Gi0/1; the adjacency holds the complete 14-byte Ethernet header*

| Output | Meaning |
|---|---|
| 192.168.20.11/32 attached to GigabitEthernet0/1 | The FIB holds a /32 entry for PC3, a host directly attached to Gi0/1 |
| 13 packets, 1202 bytes | Traffic already forwarded using this adjacency |
| Encap length 14 | The ready-made header is 14 bytes: one Ethernet II header |
| 005079660006 503BB6000101 0800 | Destination MAC (PC3) + source MAC (R1 Gi0/1) + EtherType (IPv4) |
| ARP | The adjacency was built from R1's ARP cache |

### One packet from PC1 to PC3, through CEF

1. A frame arrives on Gi0/0. R1 checks the FCS and removes the Ethernet header.
2. R1 looks up the destination 192.168.20.11 in the **FIB**: attached to Gi0/1.
3. R1 reduces the TTL from 64 to 63 and recalculates the IPv4 header checksum.
4. R1 takes the ready-made 14-byte header from the **adjacency**: 0050.7966.0006, 503b.b600.0101, 0800.
5. R1 puts the header in front of the packet, adds a new FCS, and sends the frame out of Gi0/1.

No ARP lookup and no routing-table search happen during forwarding. Everything was prepared in advance by the control plane, so the data plane only copies and sends. This is why CEF is the default forwarding method on Cisco routers.

| Method | How it works | Speed |
|---|---|---|
| Process switching | The CPU makes a full decision for every packet | Slowest |
| Fast switching | The CPU handles the first packet of a flow and caches the result | Faster |
| CEF | FIB and adjacency table are prepared before any packet arrives | Fastest; the default |

> **KEY TOPIC  ·  Control plane and data plane**
>
> The routing table and ARP are the **control plane**: they learn the network. The FIB and adjacency table are the **data plane**: they move packets. CEF connects the two. Step 4 above is the reason the destination MAC changes at a router, which Chapter 9 proves.

## 8.6 Common mistakes

| Mistake | Correct understanding |
|---|---|
| Expecting routes without a routing protocol to be impossible | Connected (C) and local (L) routes appear automatically when an interface is up/up |
| Thinking stars in a traceroute always mean a broken path | Check with ping; the destination or a firewall may not answer probes |
| Confusing administrative distance with metric | AD compares route sources; the metric compares routes from the same source |
| Expecting a router to forward packets with no matching route | With no route and no default route, it drops the packet and sends ICMP unreachable |
| Trusting what a tool prints over the wire | Capture to see what really happened |

## 8.7 Check your understanding

1. What is the difference between a C route and an L route? Why does the L route have a /32 mask?
2. When does IOS add a connected route automatically, and when does it remove it?
3. Explain how traceroute uses the TTL to discover each hop.
4. Why did R1's traceroute to PC3 show only stars, while ping worked?
5. A ping across one router from a VPCS host shows ttl=63. Explain the number.
6. What ICMP type and code did R1 send for 8.8.8.8, and what does the message contain?
7. Name the two CEF tables, what each is built from, and what the adjacency for PC3 contains.

---

[← ARP: Connecting Layer 3 to Layer 2](07-arp.md) · [Contents](../README.md#contents) · [The Packet Walk →](09-the-packet-walk.md)
