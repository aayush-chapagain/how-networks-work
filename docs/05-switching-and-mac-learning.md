# Switching and MAC Address Learning

**This chapter covers the following topics:**

- How a switch decides what to do with every frame
- Reading and searching the MAC address table
- Watching a switch learn MAC addresses
- Proving flooding and forwarding with Wireshark
- Why a switch never sees MAC addresses from another LAN
- MAC address aging

A switch is a Layer 2 device. It reads the Ethernet header of every frame and decides, in hardware and in microseconds, which port the frame must leave from. This chapter shows that decision process on SW1 and proves it with packet captures from two different cables.

## 5.1 How a switch makes decisions

A switch keeps a **MAC address table** (also called the CAM table on physical switches). Each entry links a MAC address to a port and a VLAN. For every frame it receives, the switch performs these actions:

| Action | When | What the switch does |
|---|---|---|
| Learn | Every frame | Records the frame's **source** MAC address against the port it arrived on, and resets that entry's age timer |
| Forward | The destination MAC is in the table | Sends the frame out of that one port only |
| Flood | The destination is broadcast, multicast or an unknown unicast MAC | Sends the frame out of every port in the VLAN except the port it arrived on |
| Filter | The destination MAC is on the same port the frame arrived on | Drops the frame; the destination has already received it |

> **KEY TOPIC  ·  Learn from the source, forward by the destination**
>
> A switch **learns** from the **source** MAC address and **forwards** by looking up the **destination** MAC address. It never changes either address in a frame it forwards.

## 5.2 The MAC address table

**Example 5-1  Checking the aging time**

```text
SW1# show mac address-table aging-time
```

![Figure 5-1  The global aging time is 300 seconds](../images/fig-05-01.png)

*Figure 5-1  The global aging time is 300 seconds*

An entry that is not refreshed by a new frame within **300 seconds** (5 minutes) is removed. The empty per-VLAN table below the global value means no VLAN has its own aging time.

**Example 5-2  Viewing the table and its size**

```text
SW1# show mac address-table dynamic
SW1# show mac address-table count
```

![Figure 5-2  Before the test, only R1's MAC address is in the table](../images/fig-05-02.png)

*Figure 5-2  Before the test, only R1's MAC address is in the table*

| Column | Meaning |
|---|---|
| Vlan | The VLAN in which the address was learned. A MAC table is kept per VLAN |
| Mac Address | The learned address, in Cisco dotted format (xxxx.xxxx.xxxx) |
| Type | DYNAMIC = learned from traffic and aged out; STATIC = configured by an administrator and never aged |
| Ports | The port the address was learned on, and the port used to reach it |

Only R1's address (503b.b600.0100) is present. The PCs had been silent for more than five minutes, so their entries had aged out. R1's entry remains because R1 sends a frame on Gi0/0 at least every 10 seconds, even when no user traffic flows.

> **Note**
>
> "Total Mac Address Space Available: 78394504" is a virtual value. A physical access switch typically holds between about 8,000 and 32,000 entries. When the table is full, new addresses cannot be learned and frames to them are flooded. Attackers use this in a MAC flooding attack, which port security prevents.

## 5.3 Watching the switch learn

### Clearing the table

**Example 5-3  Clearing the dynamic entries**

```text
SW1# clear mac address-table dynamic
SW1# show mac address-table dynamic
```

![Figure 5-3  The table is empty, then R1's address returns without any user traffic](../images/fig-05-03.png)

*Figure 5-3  The table is empty, then R1's address returns without any user traffic*

The first two outputs are empty. Seconds later, R1's address is back on Gi0/0, although nobody sent a ping. R1 sent a background frame (its Ethernet keepalive, every 10 seconds, or a CDP message), and SW1 learned R1's MAC address from that frame's source field. **A switch learns from every frame, not only from user traffic.** Chapter 6 identifies these background frames.

### Generating traffic between the PCs

**Example 5-4  PC1 pings PC2**

```text
PC1> clear arp
PC1> ping 192.168.10.12 -c 3
SW1# show mac address-table dynamic
```

![Figure 5-4  PC1 reaches PC2: three replies with ttl=64](../images/fig-05-04.png)

*Figure 5-4  PC1 reaches PC2: three replies with ttl=64*

![Figure 5-5  SW1 has learned PC1 on Gi0/1 and PC2 on Gi0/2](../images/fig-05-05.png)

*Figure 5-5  SW1 has learned PC1 on Gi0/1 and PC2 on Gi0/2*

SW1 learned PC1 (0050.7966.0004) on Gi0/1 from the source address of PC1's frames, and PC2 (0050.7966.0005) on Gi0/2 from PC2's replies. Every address is on the port shown in the cabling table in Chapter 2.

> **Note: TTL depends on the sender**
>
> The replies from PC2 show **ttl=64**, while replies from R1 in Chapter 3 showed ttl=255. Neither crossed a router. The difference is the starting value: VPCS (like Linux) starts at 64, and Cisco IOS starts at 255. Windows starts at 128.

## 5.4 Finding a device

"Which port is this device plugged into?" is one of the most common questions in network support. The MAC address table answers it.

**Example 5-5  Searching by address and by port**

```text
SW1# show mac address-table address 0050.7966.0004
SW1# show mac address-table interface gigabitEthernet0/0
```

![Figure 5-6  PC1 is on Gi0/1; only R1's address is learned on the uplink Gi0/0](../images/fig-05-06.png)

*Figure 5-6  PC1 is on Gi0/1; only R1's address is learned on the uplink Gi0/0*

The second command shows everything learned on the uplink to R1: only R1's own address. PC3 (0050.7966.0006) is not there, although PC3 talks to LAN A through R1. A router does not forward frames; it receives the frame, removes the Ethernet header, and builds a **new** frame for the next network with **its own** MAC address as the source. Whatever sits behind R1, SW1 sees only R1's MAC address on Gi0/0.

> **KEY TOPIC  ·  A router is a Layer 2 boundary**
>
> MAC addresses are only meaningful inside one LAN. A switch never learns the MAC addresses of hosts on the other side of a router. Chapter 9 follows a packet across R1 to prove that MAC addresses change at every router hop.

## 5.5 Proving flooding and forwarding with Wireshark

The MAC address table shows what the switch knows. A packet capture shows what the switch actually does. The test captures the same traffic on two cables at the same time: PC2's cable, where PC2 is not involved in the conversation, and R1's cable, where the destination is.

### Method

1. Clear the MAC table on SW1 and the ARP cache on PC1, so that both start without knowledge.
2. In PNETLab, right-click the PC2–SW1 link and choose Capture. Start a second capture on the SW1–R1 link.
3. From PC1, ping the default gateway.
4. In each Wireshark window, apply the display filter **arp || icmp** to hide background traffic.

**Example 5-6  The test traffic**

```text
SW1# clear mac address-table dynamic
PC1> clear arp
PC1> ping 192.168.10.1 -c 3
```

![Figure 5-7  The test ping: PC1 to its gateway, R1 Gi0/0](../images/fig-05-07.png)

*Figure 5-7  The test ping: PC1 to its gateway, R1 Gi0/0*

### What PC2's cable saw

![Figure 5-8  PC2's link with the filter arp || icmp: one ARP request, and nothing else](../images/fig-05-17.png)

*Figure 5-8  PC2's link with the filter arp || icmp: one ARP request, and nothing else*

PC2's cable carried exactly one frame of the conversation: PC1's ARP request, sent to the broadcast address. The ARP reply and all the ICMP echo requests and replies are absent.

![Figure 5-9  The ARP request: destination ff:ff:ff:ff:ff:ff, EtherType 0x0806](../images/fig-05-09.png)

*Figure 5-9  The ARP request: destination ff:ff:ff:ff:ff:ff, EtherType 0x0806*

### What R1's cable saw

![Figure 5-10  R1's link: the ARP request and R1's unicast ARP reply](../images/fig-05-11.png)

*Figure 5-10  R1's link: the ARP request and R1's unicast ARP reply*

![Figure 5-11  The ARP reply is sent directly to PC1's MAC address](../images/fig-05-13.png)

*Figure 5-11  The ARP reply is sent directly to PC1's MAC address*

![Figure 5-12  R1's link: all echo requests (ttl=64) and replies (ttl=255)](../images/fig-05-14.png)

*Figure 5-12  R1's link: all echo requests (ttl=64) and replies (ttl=255)*

> **Note**
>
> This capture shows six echo requests and six replies (seq 1 to 6) because the ping was repeated while the capture was running. Example 5-6 sends three; each one produces the same request and reply pair shown here.

![Figure 5-13  An echo request: PC1's MAC to R1's MAC, inside it PC1's IP to R1's IP](../images/fig-05-15.png)

*Figure 5-13  An echo request: PC1's MAC to R1's MAC, inside it PC1's IP to R1's IP*

![Figure 5-14  The matching echo reply, with the addresses reversed](../images/fig-05-16.png)

*Figure 5-14  The matching echo reply, with the addresses reversed*

### Comparing the two cables

| Frame | Destination MAC | On PC2's link | On R1's link | SW1's decision |
|---|---|---|---|---|
| ARP request | ff:ff:ff:ff:ff:ff (broadcast) | Yes | Yes | Flood: out of every port except Gi0/1 |
| ARP reply | 00:50:79:66:00:04 (PC1) | No | Yes | Forward to Gi0/1 only; PC1 was learned from the ARP request |
| ICMP echo request | 50:3b:b6:00:01:00 (R1) | No | Yes | Forward to Gi0/0 only; R1 was already known |
| ICMP echo reply | 00:50:79:66:00:04 (PC1) | No | Yes | Forward to Gi0/1 only |

This is the complete behaviour of a switch in one test. Only the broadcast reached PC2; every unicast frame went only to the port where its destination lives. This is why a switch is faster and more private than a hub, which repeats every frame out of every port.

### Reading the frames

| Detail | What the capture shows | Why |
|---|---|---|
| ARP target MAC | 00:00:00:00:00:00 in the request | PC1 does not know it yet; that is the question being asked |
| ARP opcode | 1 = request, 2 = reply | The same 28-byte ARP message format is used for both |
| ARP frame size | 60 bytes, with zero padding | 14-byte Ethernet header + 28-byte ARP = 42 bytes. Ethernet pads to the 60-byte minimum; the 4-byte FCS (not shown by Wireshark) makes 64 |
| ICMP frame size | 98 bytes | 14 Ethernet + 20 IPv4 + 8 ICMP + 56 data. VPCS reports bytes=56 |
| TTL | 64 in requests, 255 in replies | Different starting values: VPCS 64, Cisco IOS 255 |
| Private_66:00:04 | Wireshark's name for 00:50:79:66:00:04 | Wireshark replaces the OUI (first 3 bytes) with the registered vendor name; 00:50:79 is registered as Private |

> **Reading the hex**
>
> In Figure 5-9, the first 14 bytes of the hex pane are the Ethernet header: **ff ff ff ff ff ff** (destination), **00 50 79 66 00 04** (source), **08 06** (type: ARP). Being able to find these fields in raw bytes is a skill that CCNP and CCIE engineers use daily.

## 5.6 The second LAN

**Example 5-7  The MAC address table on SW2**

```text
PC3> ping 192.168.20.1 -c 2
SW2# show mac address-table dynamic
```

![Figure 5-15  PC3 pings its gateway, R1 Gi0/1](../images/fig-05-18.png)

*Figure 5-15  PC3 pings its gateway, R1 Gi0/1*

![Figure 5-16  SW2 knows only PC3 and R1 Gi0/1](../images/fig-05-19.png)

*Figure 5-16  SW2 knows only PC3 and R1 Gi0/1*

SW2 holds two entries: PC3 (0050.7966.0006) on Gi0/1 and **503b.b600.0101** on Gi0/0. The second address is R1's **Gi0/1** MAC, not the Gi0/0 MAC that SW1 learned. Each router interface has its own MAC address, and each LAN sees only the interface connected to it. PC1 and PC2 do not appear: their frames end at R1.

| Switch | Learned on its uplink | Learned on access ports |
|---|---|---|
| SW1 (LAN A) | 503b.b600.0100 (R1 Gi0/0) | PC1 0050.7966.0004, PC2 0050.7966.0005 |
| SW2 (LAN B) | 503b.b600.0101 (R1 Gi0/1) | PC3 0050.7966.0006 |

## 5.7 MAC address aging

To watch entries age out without waiting five minutes, the aging time was reduced to 30 seconds.

**Example 5-8  Shortening the aging time and observing the table**

```text
SW1(config)# mac address-table aging-time 30
SW1(config)# end
PC1> ping 192.168.10.12 -c 1
SW1# show mac address-table dynamic
! wait 45 seconds with no traffic from the PCs
SW1# show mac address-table dynamic
```

![Figure 5-17  After 45 seconds of silence, both PC entries have aged out; R1 remains](../images/fig-05-20.png)

*Figure 5-17  After 45 seconds of silence, both PC entries have aged out; R1 remains*

Immediately after the ping, all three addresses are present. After 45 seconds without traffic from the PCs, PC1 and PC2 are gone, but R1 is still there: its keepalives refresh the entry every 10 seconds, well inside the 30-second limit. **Aging removes only silent devices.**

**Example 5-9  Restoring the default**

```text
SW1(config)# no mac address-table aging-time 30
SW1(config)# end
SW1# show mac address-table aging-time
```

![Figure 5-18  The aging time is back to the default of 300 seconds](../images/fig-05-21.png)

*Figure 5-18  The aging time is back to the default of 300 seconds*

> **Why aging exists**
>
> Devices move: a laptop is unplugged from one port and connected to another. Aging, and relearning from the next frame, keeps the table accurate without any administrator action. When a known MAC address appears on a new port, the switch simply updates the entry.

## 5.8 Real-world scenario: finding a device

A security alert reports unusual traffic from MAC address 0050.7966.0005. The engineer must find the device and its location without walking around the building:

1. **show mac address-table address 0050.7966.0005** on the access switch shows the port: Gi0/2.
2. **show interfaces description** shows what Gi0/2 connects to: PC2. Good port descriptions turn a MAC address into a desk location.
3. If the address were learned on an uplink instead, the engineer would move to the switch on the other end of that uplink and repeat the search until the address appears on an access port.

> **Note**
>
> In a larger network, the same search across many switches is automated by network management tools and controllers such as Catalyst Center, which collect MAC tables from every switch.

## 5.9 Common mistakes

| Mistake | Correct understanding |
|---|---|
| Saying a switch learns from the destination MAC | It learns from the source MAC and forwards by the destination MAC |
| Expecting to see remote hosts' MACs on a switch | A router ends the LAN; the switch sees only the router interface's MAC |
| Thinking a switch floods all traffic | It floods only broadcast, multicast and unknown unicast frames |
| Expecting an empty table to stay empty | Background frames (keepalive, CDP, STP) refill it within seconds |
| Forgetting to restore a changed aging time | Always return lab and production changes to the intended value and verify |
| Mixing MAC formats when searching | Cisco IOS uses xxxx.xxxx.xxxx; Wireshark and VPCS use xx:xx:xx:xx:xx:xx. The address is the same |

## 5.10 Check your understanding

1. From which field of a frame does a switch learn, and which field does it use to forward?
2. After clear mac address-table dynamic, R1's address returned without any ping. Which frames taught it to the switch?
3. Why did PC2's cable carry the ARP request but not the ARP reply?
4. Why is PC3's MAC address never learned on SW1 Gi0/0?
5. SW1 learned 503b.b600.0100 for R1, but SW2 learned 503b.b600.0101. Explain why.
6. With a 30-second aging time, why did R1's entry survive while the PC entries were removed?
7. An ARP message is 28 bytes. Why is the ARP frame in Wireshark 60 bytes long?

---

[← Verifying the Physical Layer](04-physical-layer.md) · [Contents](../README.md#contents) · [Background Control-Plane Traffic →](06-background-control-plane-traffic.md)
