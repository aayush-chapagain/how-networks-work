# Background Control-Plane Traffic

**This chapter covers the following topics:**

- What a "silent" network really carries
- The Ethernet keepalive (LOOP)
- Cisco Discovery Protocol (CDP)
- Spanning Tree Protocol BPDUs
- Other background protocols
- Investigating a counter: the unknown protocol drops

Users are not the only senders on a network. Network devices constantly exchange their own frames to check links, discover neighbours and prevent loops. This is **control-plane** traffic: traffic that keeps the network working, as opposed to **data-plane** traffic, which carries user data. This chapter captures two minutes of a "silent" network and identifies every frame.

It also explains three things seen in earlier chapters: why R1's MAC address returned to SW1's table without any ping (Chapter 5), why SW1 sent thousands of packets on an idle port (Chapter 4), and how an engineer investigates an unexplained counter such as R1's unknown protocol drops.

## 6.1 Capturing the silence

A capture was started on the SW1–R1 link, and no device was touched for two minutes. No pings, no configuration.

![Figure 6-1  Two idle minutes on the SW1–R1 link: STP, LOOP, CDP, DTP, ICMPv6 and MOP](../images/fig-06-01.png)

*Figure 6-1  Two idle minutes on the SW1–R1 link: STP, LOOP, CDP, DTP, ICMPv6 and MOP*

![Figure 6-2  Statistics > Protocol Hierarchy: Spanning Tree is the largest share](../images/fig-06-02.png)

*Figure 6-2  Statistics > Protocol Hierarchy: Spanning Tree is the largest share*

| Protocol | Sent by | Destination MAC | Interval | Purpose |
|---|---|---|---|---|
| STP (BPDU) | SW1 | 01:80:c2:00:00:00 (multicast) | 2 s | Loop prevention |
| LOOP (keepalive) | R1 | R1's own MAC | 10 s | Tests that the interface can send |
| CDP | R1 and SW1 | 01:00:0c:cc:cc:cc (multicast) | 60 s | Neighbour discovery |
| DTP | SW1 | 01:00:0c:cc:cc:cc (multicast) | About 30 s | Trunk negotiation |
| ICMPv6 | Not a lab device (see 6.5) | ff02::2, ff02::16 | Varies | IPv6 router discovery |
| MOP (0x6002) | SW1 | DEC multicast | Rare | Legacy DEC remote console |

In the Protocol Hierarchy window, Spanning Tree is 59% of all frames. **Logical-Link Control** (66.7%) appears above STP, DTP and CDP because these three protocols do not use Ethernet II framing: they use **IEEE 802.3** framing with an LLC header, which you will see in the frame details below.

## 6.2 The Ethernet keepalive (LOOP)

![Figure 6-3  LOOP frames from R1, exactly 10 seconds apart](../images/fig-06-03.png)

*Figure 6-3  LOOP frames from R1, exactly 10 seconds apart*

![Figure 6-4  A LOOP frame: source and destination are both R1's own MAC address](../images/fig-06-04.png)

*Figure 6-4  A LOOP frame: source and destination are both R1's own MAC address*

R1 sends a keepalive every **10 seconds** (2.27 s, 12.29 s, 22.31 s ...), which matches "Keepalive set (10 sec)" in show interfaces. The protocol is the Ethernet **Configuration Test Protocol** (EtherType **0x9000**).

| Field | Value | Meaning |
|---|---|---|
| Destination MAC | 50:3b:b6:00:01:00 (R1) | The frame is addressed to its own sender |
| Source MAC | 50:3b:b6:00:01:00 (R1) | R1 Gi0/0 |
| Type | 0x9000 (Loopback) | Configuration Test Protocol |
| Function | Reply (1) | The frame carries the final reply, so no device needs to answer it |
| Data | 40 bytes of zeros | Padding to reach the 60-byte minimum frame size |

R1 is simply checking that its interface can transmit. When SW1 receives the frame, it applies the rules from Chapter 5: it **learns** the source MAC (R1 on Gi0/0), looks up the destination (also R1 on Gi0/0) and, because the destination is on the arrival port, **filters** the frame. This is why R1's entry returned to the MAC table within seconds of being cleared, and why it never aged out.

> **KEY TOPIC  ·  The keepalive and the MAC table**
>
> R1's keepalive keeps its MAC address permanently in SW1's table. It is learned and then filtered: a perfect example of two switch actions on one frame.

## 6.3 Cisco Discovery Protocol (CDP)

![Figure 6-5  CDP messages from R1 and SW1](../images/fig-06-05.png)

*Figure 6-5  CDP messages from R1 and SW1*

R1 sends CDP at 38.5 s, 96.1 s and 145.4 s: about every **60 seconds**. Cisco devices add a small random variation (jitter) so that neighbours do not all send at the same moment. SW1's own CDP messages are interleaved with R1's.

![Figure 6-6  The CDP frame header: IEEE 802.3 framing, multicast destination, TTL 180 seconds](../images/fig-06-06.png)

*Figure 6-6  The CDP frame header: IEEE 802.3 framing, multicast destination, TTL 180 seconds*

![Figure 6-7  Inside a CDP message: device name, software version, IP address and port](../images/fig-06-07.png)

*Figure 6-7  Inside a CDP message: device name, software version, IP address and port*

| CDP field | Value from R1 | Why it is useful |
|---|---|---|
| Destination MAC | 01:00:0c:cc:cc:cc | Cisco multicast address; switches flood it, Cisco devices process it |
| Version / TTL | 2 / 180 seconds | CDPv2; a neighbour is deleted if nothing is heard for 180 seconds |
| Device ID | R1 | The hostname |
| Software Version | IOSv 15.9(3)M9 | Exact IOS version, compiled 08-Feb-24 |
| Addresses | 192.168.10.1 | The IP address on the sending interface |
| Port ID | GigabitEthernet0/0 | The port that sent the message |
| PID / SN | IOSv / 9BL41WIP4A26U6T0NHHGX | Hardware model and serial number |

**Example 6-1  What R1 learned through CDP**

```text
R1# show cdp neighbors
R1# show cdp neighbors detail
R1# show cdp
```

![Figure 6-8  R1's CDP neighbours: SW1 on Gi0/0 and SW2 on Gi0/1](../images/fig-06-08.png)

*Figure 6-8  R1's CDP neighbours: SW1 on Gi0/0 and SW2 on Gi0/1*

![Figure 6-9  CDP detail: version, native VLAN and duplex of each neighbour](../images/fig-06-09.png)

*Figure 6-9  CDP detail: version, native VLAN and duplex of each neighbour*

![Figure 6-10  Global CDP timers: send every 60 seconds, holdtime 180 seconds](../images/fig-06-10.png)

*Figure 6-10  Global CDP timers: send every 60 seconds, holdtime 180 seconds*

Without any configuration, R1 knows that SW1 is connected to its Gi0/0 through SW1's Gi0/0, that SW2 is connected to Gi0/1, that both are switches (capability **S**), and which IOS version they run. The Holdtime counts down from 180 and is reset each time a CDP message arrives. The switches show no entry address because they have no IP address.

CDP detail also reports the neighbour's **native VLAN** and **duplex**. If these do not match on the two ends of a link, IOS logs **%CDP-4-NATIVE_VLAN_MISMATCH** or **%CDP-4-DUPLEX_MISMATCH**. CDP can therefore detect the duplex mismatch described in Chapter 4.

> **Real-world use**
>
> CDP is the fastest way to draw an unknown network: log in to one device, run show cdp neighbors, then log in to each neighbour and repeat. Engineers use it to check cabling against the documentation.

> **Security**
>
> CDP gives the device name, IOS version, model, serial number and IP address to anyone connected to the port. An attacker uses the IOS version to search for vulnerabilities. Disable CDP on ports that face users or the internet with **no cdp enable** (per interface), or globally with **no cdp run**. LLDP (IEEE 802.1AB) is the vendor-neutral equivalent; it is disabled by default on most Cisco IOS devices.

## 6.4 Spanning Tree BPDUs

![Figure 6-11  BPDUs from SW1, one every 2 seconds](../images/fig-06-11.png)

*Figure 6-11  BPDUs from SW1, one every 2 seconds*

![Figure 6-12  A Configuration BPDU: SW1 announces itself as the root bridge](../images/fig-06-12.png)

*Figure 6-12  A Configuration BPDU: SW1 announces itself as the root bridge*

**Example 6-2  Spanning Tree on SW1**

```text
SW1# show spanning-tree
```

![Figure 6-13  SW1 is the root bridge; every port is designated and forwarding](../images/fig-06-13.png)

*Figure 6-13  SW1 is the root bridge; every port is designated and forwarding*

A switch sends a **Configuration BPDU** (Bridge Protocol Data Unit) out of every forwarding port every **2 seconds** (the Hello Time). The BPDUs prevent Layer 2 loops: if two paths existed between switches, STP would block one. In this lab there is no redundant path, but SW1 still sends BPDUs, because it cannot know that no other switch will be connected.

| BPDU field (Figure 6-12) | show spanning-tree (Figure 6-13) | Meaning |
|---|---|---|
| Root Identifier 32768 / 1 / 50:d5:35:00:02:00 | Root ID Priority 32769, Address 50d5.3500.0200 | Priority 32768 + VLAN 1 (sys-id-ext) = 32769 |
| Bridge Identifier = Root Identifier | This bridge is the root | SW1 is the root bridge: it is the only switch in its STP domain |
| Root Path Cost 0 | — | The root's own cost to itself is 0 |
| Port identifier 0x8001 | Gi0/0 Prio.Nbr 128.1 | 0x80 = priority 128, 0x01 = port number 1 |
| Hello 2, Max Age 20, Forward Delay 15 | Same timers | The 802.1D default timers, in seconds |
| Destination 01:80:c2:00:00:00 | — | The IEEE STP multicast address |

SW1 and SW2 are separate STP domains, because R1 does not run Spanning Tree and does not forward BPDUs: each switch is its own root. **protocol ieee** means classic 802.1D STP, run per VLAN (Cisco PVST+). Each Gigabit port has STP cost **4** and type **P2p** (point-to-point, full duplex).

> **Note: virtual lab**
>
> show spanning-tree lists Gi0/3 to Gi1/3 as forwarding, although show interfaces status reported them as notconnect. On a physical switch, ports without a link are not listed. This is a behaviour of the IOSvL2 image. STP is covered in depth in its own lab series.

> **KEY TOPIC  ·  Why SW1 sent thousands of packets**
>
> One BPDU every 2 seconds is 1,800 BPDUs per hour on every forwarding port. This explains the high output packet count on an idle switch port in Chapter 4.

## 6.5 Other background protocols

![Figure 6-14  An ICMPv6 Router Solicitation from an address outside the lab](../images/fig-06-14.png)

*Figure 6-14  An ICMPv6 Router Solicitation from an address outside the lab*

| Protocol | What it is | Covered in |
|---|---|---|
| DTP (Dynamic Trunking Protocol) | SW1 offers to form a trunk on Gi0/0. R1 does not run DTP, so no trunk forms and the port stays an access port | VLANs and trunking lab |
| ICMPv6 Router Solicitation and MLD report | An IPv6 host looking for an IPv6 router (ff02::2) and joining multicast groups (ff02::16). No lab device has IPv6 configured | IPv6 lab |
| MOP (DEC Remote Console, 0x6002) | A legacy protocol from Digital Equipment Corporation that Cisco IOS still sends occasionally | Device hardening |

The ICMPv6 frames come from source MAC **8e:f4:7e:ab:03:b5**, which belongs to no device in the topology. The second hex digit, **e** (binary 1110), has the **locally administered** bit set: the address was generated by software, not burned in by a manufacturer. It is most likely the virtual interface that the PNETLab host uses for the capture, which runs IPv6 by default. In a real network, unexpected frames like these are the first clue to an unknown device on a segment.

> **Security hardening**
>
> On an access port that connects to a PC, disable DTP with **switchport mode access** and **switchport nonegotiate**. On ports where they are not needed, disable CDP with **no cdp enable** and MOP with **no mop enabled**. Every protocol that is turned off is one less thing an attacker can use.

## 6.6 Investigating a counter: the unknown protocol drops

### What the counter means

**Unknown protocol drops** counts frames that arrive at an interface for a protocol the device does not run. The device cannot use them, so it discards them and adds 1 to the counter. In Chapter 4, R1 Gi0/0 showed 162.

### Why an engineer investigates it

A professional engineer does not ignore a number they cannot explain. In a real network, a rising unknown protocol counter can point to a misconfigured neighbour (for example, a switch trying to form a trunk with a router), an unexpected device on the segment, or someone probing the network with unusual frames. The question is always the same: **what is causing it, and is it a problem?**

### The method

| Step | What you do | In this lab |
|---|---|---|
| 1. Observe | Notice a value you cannot explain | 162 unknown protocol drops on R1 Gi0/0 |
| 2. Hypothesise | Suggest one possible cause | Maybe it is the STP BPDUs, or DTP, or IPv6 frames |
| 3. Test | Predict what the counter will do if the idea is right, then measure | Watch the counter while the suspected traffic is present |
| 4. Conclude | Keep the idea only if the evidence agrees | Each idea was kept or rejected on evidence alone |

### The three tests

![Figure 6-15  Test 1: the counter rose by only 1 in about one minute](../images/fig-06-15.png)

*Figure 6-15  Test 1: the counter rose by only 1 in about one minute*

![Figure 6-16  Test 2: DTP disabled on SW1 Gi0/0 at 11:40:08](../images/fig-06-17.png)

*Figure 6-16  Test 2: DTP disabled on SW1 Gi0/0 at 11:40:08*

![Figure 6-17  Test 2: R1's counter, cleared at 11:32:34, stayed at 0](../images/fig-06-18.png)

*Figure 6-17  Test 2: R1's counter, cleared at 11:32:34, stayed at 0*

![Figure 6-18  Test 3: a new capture produced eight IPv6 frames](../images/fig-06-19.png)

*Figure 6-18  Test 3: a new capture produced eight IPv6 frames*

![Figure 6-19  Test 3: the counter was still 0 at 11:45:48](../images/fig-06-20.png)

*Figure 6-19  Test 3: the counter was still 0 at 11:45:48*

| Hypothesis | Prediction if true | Evidence | Result |
|---|---|---|---|
| STP BPDUs (every 2 s) | About +30 per minute | +1 in one minute (Figure 6-15) | Rejected |
| DTP from SW1 (every ~30 s) | About +2 per minute while DTP runs | 0 for 7.5 minutes while DTP was still running (Figures 6-16, 6-17) | Rejected |
| IPv6 from the capture interface | +1 for each IPv6 frame | 8 IPv6 frames, counter still 0 (Figures 6-18, 6-19) | Rejected |

### Conclusion

None of the steady background traffic increases the counter. The earlier drops came in bursts during the lab work, most likely during events such as restarting nodes, and the counter now stays at **0**. So there is **no current fault**. The exact source of the earlier burst is not identified, and the report says so instead of guessing.

> **KEY TOPIC  ·  Evidence beats guesses**
>
> Two of the three hypotheses came from an AI assistant, and both were proved wrong by simple tests. CCNA v2.0 expects you to judge recommendations from tools and AI assistants. Accept an explanation only when the evidence supports it.

> **How to report it**
>
> Weak: "I think it is DTP."  Professional: "I tested BPDUs, DTP and the capture interface and ruled all three out. The counter is stable at 0, so there is no current fault. I will monitor it."

## 6.7 Common mistakes

| Mistake | Correct understanding |
|---|---|
| Thinking an idle network carries no traffic | Control-plane protocols send frames every few seconds |
| Expecting STP only where there are loops | Every switch sends BPDUs on every forwarding port, loop or not |
| Leaving CDP enabled on user or internet-facing ports | It reveals the model, IOS version and addresses to anyone |
| Expecting R1 to forward BPDUs between LANs | Routers do not run or forward STP; each LAN is its own STP domain |
| Assuming a counter's cause from its name | Measure its rate and test the hypothesis |

## 6.8 Check your understanding

1. What is the difference between control-plane and data-plane traffic? Give one example of each from this lab.
2. Why are the source and destination MAC addresses of R1's keepalive the same, and what does SW1 do with the frame?
3. List four pieces of information that CDP revealed about R1. Why is this a security risk?
4. How often does SW1 send BPDUs, and what does Root Path Cost 0 tell you?
5. Explain how 32768 / 1 in the BPDU becomes priority 32769 in show spanning-tree.
6. Describe the four steps used to investigate the unknown protocol drops, and why BPDUs were rejected.
7. How can you tell that the MAC address 8e:f4:7e:ab:03:b5 was not burned in by a manufacturer?

---

[← Switching and MAC Address Learning](05-switching-and-mac-learning.md) · [Contents](../README.md#contents) · [ARP: Connecting Layer 3 to Layer 2 →](07-arp.md)
