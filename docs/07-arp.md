# ARP: Connecting Layer 3 to Layer 2

**This chapter covers the following topics:**

- Why ARP is needed
- Reading the ARP cache on a host and on a router
- Who a host sends its ARP request for
- The Cisco IOS first-packet drop
- Gratuitous ARP and ARP cache refresh
- ARP probes and duplicate address detection
- ARP timers compared with MAC aging

A host knows the **IP address** it wants to reach, but an Ethernet frame needs a **MAC address**. The Address Resolution Protocol (ARP, RFC 826) connects the two: it finds the MAC address that belongs to an IPv4 address on the local network. Without ARP, no IPv4 packet could leave a host on Ethernet.

> **KEY TOPIC  ·  Where ARP sits**
>
> ARP messages travel directly inside Ethernet frames (EtherType **0x0806**), with no IP header. ARP serves Layer 3 by mapping IP addresses to MAC addresses, so it is often called a **Layer 2.5** protocol. RFC 1122 places it in the Link layer of the TCP/IP model.

## 7.1 The ARP cache

A device stores the answers it receives in its **ARP cache**, so that it does not have to ask again for every packet.

**Example 7-1  The ARP caches of R1 and PC1**

```text
R1# show ip arp
PC1> show arp
```

![Figure 7-1  R1's ARP cache: its own two addresses and two hosts](../images/fig-07-01.png)

*Figure 7-1  R1's ARP cache: its own two addresses and two hosts*

![Figure 7-2  PC1's ARP cache is empty](../images/fig-07-02.png)

*Figure 7-2  PC1's ARP cache is empty*

| Column | Meaning | In Figure 7-1 |
|---|---|---|
| Protocol | The Layer 3 protocol | Internet = IPv4 |
| Address | The IPv4 address | Two router interfaces and two hosts |
| Age (min) | Minutes since the entry was learned or refreshed; - means the router's own address, which never ages | 192.168.10.1 and 192.168.20.1 show -; the hosts show 53 and 54 minutes |
| Hardware Addr | The MAC address | R1's own interface MACs and the hosts' MACs |
| Type | ARPA = Ethernet II encapsulation | ARPA |
| Interface | Where the device is reached | Gi0/0 for LAN A, Gi0/1 for LAN B |

R1 lists its **own** addresses with age **-**: these are permanent entries that let R1 answer ARP requests for its interfaces. PC2 is missing because R1 has not exchanged traffic with PC2 recently. PC1's VPCS cache is empty because it was cleared and VPCS entries expire quickly.

## 7.2 Who does a host send its ARP request for?

This is the most important question about ARP. PC1 (192.168.10.11/24) pings PC3 (192.168.20.11), which is in a different network. Before it sends anything, PC1 compares the destination with its own network:

1. PC1's network is 192.168.10.0/24. The destination 192.168.20.11 is **not** in it.
2. So the packet must go to the **default gateway**, 192.168.10.1.
3. PC1 therefore needs the gateway's MAC address, not PC3's. It sends ARP for **192.168.10.1**.

**Example 7-2  PC1 pings a host in another network**

```text
PC1> clear arp
PC1> ping 192.168.20.11 -c 3
PC1> show arp
```

![Figure 7-3  PC1 reaches PC3; the replies show ttl=63](../images/fig-07-03.png)

*Figure 7-3  PC1 reaches PC3; the replies show ttl=63*

![Figure 7-4  PC1's ARP request asks for the gateway, 192.168.10.1, not for PC3](../images/fig-07-04.png)

*Figure 7-4  PC1's ARP request asks for the gateway, 192.168.10.1, not for PC3*

![Figure 7-5  After the ping, PC1 knows only the gateway's MAC address](../images/fig-07-05.png)

*Figure 7-5  After the ping, PC1 knows only the gateway's MAC address*

The capture proves it: "Who has **192.168.10.1**? Tell 192.168.10.11". PC1's ARP cache afterwards holds only R1's Gi0/0 MAC address. PC1 never learns PC3's MAC address, and does not need it: every packet to PC3 is sent in a frame addressed to R1.

> **KEY TOPIC  ·  The rule**
>
> **Same network:** ARP for the destination itself.  **Different network:** ARP for the default gateway. A host never sends ARP for a host in another network.

The replies also show **ttl=63**. PC3 (VPCS) starts at 64, and R1 reduced the TTL by 1 when it routed the reply. Compare ttl=64 for PC2 in the same LAN (Chapter 5). This is the first direct evidence of routing; Chapter 8 studies it.

> **Note: 42 or 60 bytes?**
>
> On PC1's own cable, PC1's ARP request is 42 bytes; R1's reply is 60 bytes. VPCS sends the frame without padding. The same request seen on PC2's cable in Chapter 5 was 60 bytes, padded to the Ethernet minimum on its way through SW1. On real hardware, the NIC adds the padding.

## 7.3 The Cisco IOS first-packet drop

**Example 7-3  Pinging after the ARP cache is cleared**

```text
R1# clear arp-cache
R1# ping 192.168.10.12
```

![Figure 7-6  The first echo fails while ARP resolves: .!!!!](../images/fig-07-06.png)

*Figure 7-6  The first echo fails while ARP resolves: .!!!!*

The result is **.!!!!**, a success rate of 80 percent. R1 had no ARP entry for PC2, so it had to send an ARP request before it could build the first frame. The first echo request was not sent, and its 2-second timer expired (**.**). By then ARP had completed, and the next four succeeded (**!**).

| Sender | Result when the ARP entry is missing | Why |
|---|---|---|
| Cisco IOS (R1) | .!!!! (first packet lost) | IOS does not hold the packet that triggered ARP |
| VPCS (PC1) | All replies, 0% loss (Chapter 5) | VPCS waits for ARP to finish, then sends the ping |

> **Exam and real world**
>
> A single **.** at the start of a Cisco ping is normal after a cache was cleared or a device was just connected. It is not a fault. A ping that keeps failing is.

## 7.4 Gratuitous ARP and cache refresh

What does R1 do when its ARP cache is cleared? debug arp shows every ARP message R1 sends and receives.

**Example 7-4  Watching ARP with debug**

```text
R1# debug arp
R1# clear arp-cache
R1# undebug all
```

![Figure 7-7  debug arp: two gratuitous ARPs, three unicast refresh requests and three replies](../images/fig-07-07.png)

*Figure 7-7  debug arp: two gratuitous ARPs, three unicast refresh requests and three replies*

| Debug line | What R1 did |
|---|---|
| flushing ARP entries for all interfaces | Removed all dynamic entries |
| sent rep src 192.168.10.1 ... dst 192.168.10.1 ffff.ffff.ffff Gi0/0 | A **gratuitous ARP** on each interface: R1 announces its own IP and MAC to the whole LAN |
| sent req src 192.168.10.1 ... dst 192.168.10.11 0050.7966.0004 | A **unicast** ARP request to each host that was in the cache, to refresh the entry |
| rcvd rep src 192.168.10.11 0050.7966.0004 | The host's reply; the entry is back in the cache |

![Figure 7-8  ARP on PC1's cable: requests, replies, gratuitous ARPs and unicast refresh requests](../images/fig-07-08.png)

*Figure 7-8  ARP on PC1's cable: requests, replies, gratuitous ARPs and unicast refresh requests*

![Figure 7-9  A gratuitous ARP: sender IP and target IP are both 192.168.10.1, sent to broadcast](../images/fig-07-09.png)

*Figure 7-9  A gratuitous ARP: sender IP and target IP are both 192.168.10.1, sent to broadcast*

A **gratuitous ARP** is an ARP message that nobody asked for. Sender IP and target IP are the same (192.168.10.1), and it is sent to the broadcast address, so every host on the LAN receives it. Its purpose is to announce "192.168.10.1 is at 50:3b:b6:00:01:00", so that every host updates its cache. Devices send gratuitous ARP when an interface comes up, when an address changes, and when a backup router takes over a gateway address (first-hop redundancy, for example HSRP).

Figure 7-8 also confirms switching behaviour from Chapter 5. R1's refresh request to PC1 (frame 118, destination Private_66:00:04) appears on PC1's cable. Its refresh request to PC2 does not, because it was unicast to PC2's MAC address and SW1 forwarded it only to Gi0/2. In contrast, frame 126, "Who has 192.168.10.12?", is a broadcast: when R1 pinged PC2 in Example 7-3, it had no entry for PC2 at all.

> **Security**
>
> Any device can send a gratuitous ARP claiming to be the gateway. Hosts accept it and send their traffic to the attacker: an **ARP spoofing** (ARP poisoning) attack, used for man-in-the-middle interception. **Dynamic ARP Inspection (DAI)** on Cisco switches blocks it; it is part of the CCNA security domain.

## 7.5 ARP probes and duplicate address detection

**Example 7-5  Re-entering PC2's address**

```text
PC2> ip 192.168.10.12/24 192.168.10.1
```

![Figure 7-10  VPCS checks for duplicates before using the address](../images/fig-07-10.png)

*Figure 7-10  VPCS checks for duplicates before using the address*

![Figure 7-11  The ARP probe in the capture list](../images/fig-07-11.png)

*Figure 7-11  The ARP probe in the capture list*

![Figure 7-12  An ARP probe: sender IP 0.0.0.0, target IP 192.168.10.12](../images/fig-07-12.png)

*Figure 7-12  An ARP probe: sender IP 0.0.0.0, target IP 192.168.10.12*

Before using its address, PC2 sends an **ARP probe** (RFC 5227). The sender IP is **0.0.0.0** because PC2 does not yet own the address, and the target IP is **192.168.10.12**, the address it wants to use. If any device replies, the address is already in use and PC2 reports a duplicate. No reply came, so the address is free. Windows, macOS and Linux perform the same check, which is why you see an "IP address conflict" warning when two devices share an address.

| ARP type | Sender IP | Target IP | Destination MAC | Purpose |
|---|---|---|---|---|
| Request | Own IP | Wanted IP | Broadcast | Find a MAC address |
| Reply | Own IP | Requester's IP | Unicast | Give the MAC address |
| Gratuitous | Own IP | Own IP | Broadcast | Announce or update |
| Probe | 0.0.0.0 | Wanted IP | Broadcast | Check for a duplicate before use |

## 7.6 ARP timers and MAC aging

**Example 7-6  The ARP timeout on R1**

```text
R1# show interfaces gigabitEthernet0/0 | include ARP
```

![Figure 7-13  The ARP timeout is 4 hours](../images/fig-07-13.png)

*Figure 7-13  The ARP timeout is 4 hours*

|  | MAC address table | ARP cache |
|---|---|---|
| Kept by | Switches | Hosts and routers |
| Maps | MAC address → port | IP address → MAC address |
| Default timer (Cisco) | 300 seconds (5 minutes) | 4 hours |
| What changes often | Which port a device is on: devices move | Which MAC owns an IP: rarely |
| Why that length | Short, so the table follows moving devices | Long, to avoid unnecessary broadcasts; gratuitous ARP handles changes |

The two timers are different because the two tables answer different questions. A laptop moves from one port to another many times a day, so the switch must forget old locations quickly. The MAC address behind an IP address rarely changes, so a router can keep it for hours; when it does change, a gratuitous ARP updates every cache at once. Hosts use shorter timers than routers: Windows and Linux keep entries for seconds to minutes.

> **CCNP note**
>
> Because the router keeps ARP entries for 4 hours but the switch forgets MAC addresses after 5 minutes, a router can keep sending frames to a MAC address the switch no longer knows. The switch then floods them (unknown unicast flooding). In designs with asymmetric routing, engineers align the two timers to avoid this.

## 7.7 Common mistakes

| Mistake | Correct understanding |
|---|---|
| Thinking a host sends ARP for a remote host | It sends ARP for its default gateway |
| Treating .!!!! as a fault | Normal Cisco behaviour while ARP resolves |
| Expecting ARP inside an IP packet | ARP is carried directly in Ethernet (0x0806), with no IP header |
| Thinking ARP replies are broadcast | Replies are unicast; requests, gratuitous ARPs and probes are broadcast |
| Mixing up the ARP timeout and MAC aging | Different tables, different purposes, different timers |
| Trusting every gratuitous ARP | It can be spoofed; DAI protects against this |

## 7.8 Check your understanding

1. PC1 pings PC3 in another network. For which IP address does PC1 send its ARP request, and why?
2. What does an age of - mean in show ip arp?
3. Why does a Cisco router show .!!!! after clear arp-cache, while VPCS shows no loss?
4. What is special about the sender and target IP addresses in a gratuitous ARP? Give two reasons a device sends one.
5. Why is the sender IP 0.0.0.0 in an ARP probe?
6. Why did R1's refresh request to PC2 not appear on PC1's cable?
7. Explain why the MAC aging time is 5 minutes but the ARP timeout is 4 hours.

---

[← Background Control-Plane Traffic](06-background-control-plane-traffic.md) · [Contents](../README.md#contents) · [Routing Between Networks →](08-routing-between-networks.md)
