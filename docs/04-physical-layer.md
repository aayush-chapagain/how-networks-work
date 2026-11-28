# Verifying the Physical Layer

**This chapter covers the following topics:**

- Reading switch port status, duplex and speed
- Reading show interfaces line by line
- Interface error counters and what causes them
- The hardware view with show controllers
- The three interface states and their log messages

Layer 1 is where most real network faults begin: an unplugged cable, a damaged connector, a port that was never enabled, or two devices that disagree on duplex. Before you troubleshoot MAC addresses, ARP or routing, prove that the physical link is up and healthy. This chapter shows how to do that with four commands.

## 4.1 Switch port status at a glance

**Example 4-1  Displaying all switch ports**

```text
SW1# show interfaces status
```

![Figure 4-1  SW1 port status: three connected ports, five notconnect](../images/fig-04-01.png)

*Figure 4-1  SW1 port status: three connected ports, five notconnect*

| Column | What it shows | In Figure 4-1 |
|---|---|---|
| Port | The interface in short form | Gi0/0 to Gi1/3: eight ports |
| Name | The interface description | The descriptions set in Chapter 3 |
| Status | connected = a link signal is present; notconnect = no signal; disabled = shut down; err-disabled = shut down by the switch after a violation | Gi0/0, Gi0/1 and Gi0/2 are connected |
| Vlan | The access VLAN, or trunk | All ports are in the default VLAN 1 |
| Duplex / Speed | a- means the value was auto-negotiated | a-full; speed shows auto |
| Type | The media type | RJ45 (copper) |

This is the fastest Layer 1 check on a switch: one line per port, with the description beside the status. An engineer who receives the ticket "PC2 has no network" can confirm in seconds whether PC2's port is connected.

> **Note: virtual versus real hardware**
>
> On a physical Catalyst switch, a connected Gigabit port shows **a-full a-1000**, and an unused port shows **auto auto**. The IOSvL2 virtual NIC does not report a negotiated speed, so every port shows **auto**, and even notconnect ports show a-full. Read these two columns with care in a virtual lab.

## 4.2 Reading show interfaces

**show interfaces** is the most important Layer 1 and Layer 2 command in Cisco IOS. Learn to read it from top to bottom.

**Example 4-2  Detailed interface information on SW1**

```text
SW1# show interfaces gigabitEthernet0/1
```

![Figure 4-2  SW1 Gi0/1, the port connected to PC1](../images/fig-04-02.png)

*Figure 4-2  SW1 Gi0/1, the port connected to PC1*

| Line | Meaning |
|---|---|
| GigabitEthernet0/1 is up, line protocol is up (connected) | Layer 1 is up and Layer 2 is up. The word connected appears on switch ports only |
| Hardware is iGbE, address is 50d5.3500.0201 (bia 50d5.3500.0201) | The emulated Intel Gigabit NIC and the port's MAC address. bia = burned-in address |
| MTU 1500 bytes, BW 1000000 Kbit/sec, DLY 10 usec | Largest payload per frame; bandwidth (1 Gbps) and delay, used by some routing protocols to calculate cost |
| reliability 255/255, txload 1/255, rxload 1/255 | 255/255 = no errors; load 1/255 = the link is almost idle |
| Encapsulation ARPA | Ethernet II framing (ARPA is Cisco's name for it) |
| Keepalive set (10 sec) | The Ethernet loopback keepalive studied in Chapter 6 |
| Auto Duplex, Auto Speed, media type is RJ45 | Duplex and speed are negotiated; copper port |
| Last clearing of "show interface" counters never | The counters have been counting since boot. Use clear counters to start a fresh baseline |
| Input queue 0/75/0/0 ... Total output drops: 0 | No packets were dropped because a queue was full |

**Example 4-3  Detailed interface information on R1**

```text
R1# show interfaces gigabitEthernet0/0
```

![Figure 4-3  R1 Gi0/0: the router interface also shows its IPv4 address](../images/fig-04-03.png)

*Figure 4-3  R1 Gi0/0: the router interface also shows its IPv4 address*

The router output has the same structure, with two differences. It shows **Internet address is 192.168.10.1/24**, because a router interface is a Layer 3 interface, and the first line has no (connected) label. The MAC address 503b.b600.0100 matches the address recorded in Chapter 2.

> **KEY TOPIC  ·  Interface MAC addresses**
>
> Every Ethernet interface has its own MAC address, including every switch port. A switch uses its port MACs as the source address of the frames it creates itself, such as Spanning Tree BPDUs and CDP messages. It does **not** change the MAC addresses of the frames it forwards.

## 4.3 Interface counters

The counters at the bottom of show interfaces are the evidence for Layer 1 and Layer 2 health. On a healthy full-duplex link, every error counter stays at zero.

| Counter | What it counts | Typical cause |
|---|---|---|
| input errors | The total of all receive errors | Any of the problems below |
| CRC | Frames whose FCS check failed: the frame was damaged on the way | Bad cable or connector, interference, duplex mismatch |
| runts | Frames shorter than 64 bytes | Collisions, duplex mismatch, faulty NIC |
| giants | Frames larger than the maximum (1518 bytes) | MTU mismatch, faulty NIC |
| collisions | Frames that collided while being sent | Normal only on half-duplex links |
| late collision | A collision after the first 64 bytes were sent | Duplex mismatch, or a cable longer than 100 m |
| lost carrier / no carrier | The link signal disappeared while sending | Cable unplugged, remote device restarted |
| interface resets | Times the interface was reset | Link flaps, keepalive problems, configuration changes |
| output drops | Packets dropped because the output queue was full | Congestion |

Now read the counters in Figures 4-2 and 4-3:

- All CRC, runt, giant, collision and late collision counters are **0**. Both links are healthy and running full duplex.
- **2 interface resets** on both devices. These were most likely counted when the links came up at boot and after the nodes were restarted, not during normal operation.
- **1 lost carrier** on R1 Gi0/0. The signal dropped once, most likely while SW1 was restarting. One event during a planned restart is not a fault; a counter that keeps rising is.
- **162 unknown protocol drops** on R1. R1 received frames for a protocol it does not run and discarded them. This is normal on a router port that connects to a switch. Chapter 6 investigates this counter step by step.

> **Note: counters on IOSvL2**
>
> SW1 Gi0/1 shows only 6 packets input and 0 broadcasts, although PC1 has sent ARP broadcasts and pings. On this virtual switch, frames forwarded in the switching path are not all counted on the port. Use the error counters for health checks, but do not use IOSvL2 packet counts to measure traffic. On physical switches the counters are accurate.

> **Best practice**
>
> Counters that are not zero only matter if they are **increasing**. Run **clear counters** *interface*, wait a few minutes or reproduce the problem, then run show interfaces again. A rising CRC count points to a physical problem; a stable one is history.

## 4.4 The hardware view: show controllers

**Example 4-4  Displaying the controller of R1 Gi0/0**

```text
R1# show controllers gigabitEthernet0/0
```

![Figure 4-4  The top of the show controllers output for R1 Gi0/0](../images/fig-04-04.png)

*Figure 4-4  The top of the show controllers output for R1 Gi0/0*

**show controllers** shows the interface from the hardware and driver point of view, below the IOS interface layer:

| Line | Meaning |
|---|---|
| Hardware is iGbE | The NIC type; in IOSv this is an emulated Intel Gigabit Ethernet card |
| network link is up | The physical layer itself reports a link signal |
| loopback type is none | The interface is not in a test loopback mode |
| Media RJ45 / Media Change Count: 0 | Copper media; the media type has not changed since boot |
| MAC registers ... | Raw hardware register values, used by Cisco TAC for driver troubleshooting. Not needed for CCNA |

The output is long. To see only the useful lines, filter it:

```text
R1# show controllers gigabitEthernet0/0 | include link|Media
```

> **Note**
>
> On real routers with serial interfaces, show controllers is the command that tells you which end of the cable is DCE and whether a clock rate is set. On Ethernet it is mainly a hardware confirmation that the link is up.

## 4.5 The three interface states

An interface can be enabled with no cable, or shut down with a perfect cable. The status and log messages tell you which. R1 Gi0/2 has no cable connected, which makes it ideal for a test.

### Enabling a port with no cable

**Example 4-5  Enabling an interface that has no cable**

```text
R1(config)# interface gigabitEthernet0/2
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ip interface brief
```

![Figure 4-5  Gi0/2 is enabled but has no signal: down/down](../images/fig-04-05.png)

*Figure 4-5  Gi0/2 is enabled but has no signal: down/down*

After no shutdown, IOS logs **%LINK-3-UPDOWN ... changed state to down**. The interface is no longer shut down, but Layer 1 finds no signal. There is no LINEPROTO message, because the line protocol never came up. show ip interface brief now shows Gi0/2 as **down / down**, which is different from Gi0/3, still **administratively down / down**.

### Shutting the port down again

**Example 4-6  Returning Gi0/2 to the shut-down state**

```text
R1(config)# interface gigabitEthernet0/2
R1(config-if)# shutdown
```

![Figure 4-6  The shutdown command produces a different log message](../images/fig-04-06.png)

*Figure 4-6  The shutdown command produces a different log message*

This time IOS logs **%LINK-5-CHANGED ... changed state to administratively down**. Compare the two messages: a cable or signal event is LINK-3-UPDOWN (severity 3, error), while an administrator's action is LINK-5-CHANGED (severity 5, notification).

> **KEY TOPIC  ·  Interface states and log messages**
>
> Learn this table for the exam and for every troubleshooting ticket.

| Status / Protocol | Meaning | Log message | Action |
|---|---|---|---|
| up / up | Working | LINK-3-UPDOWN up, then LINEPROTO-5-UPDOWN up | None |
| administratively down / down | Shut down by configuration | LINK-5-CHANGED administratively down | no shutdown, if the port should be in use |
| down / down | Enabled, but no Layer 1 signal | LINK-3-UPDOWN down | Check the cable, the remote device and the remote port |
| up / down | Signal present, but Layer 2 is failing | LINEPROTO-5-UPDOWN down | Check encapsulation, keepalives, or (on serial) clocking |

> **Best practice**
>
> Keep unused interfaces shut down, as R1 Gi0/2 and Gi0/3 are. An enabled but unused port is an open door: on a switch, anyone who plugs in a cable joins the network.

## 4.6 Real-world scenario: duplex mismatch

A user reports that file transfers to a server are very slow, although ping works. The engineer checks the switch port:

```text
SW1# show interfaces gigabitEthernet0/5
GigabitEthernet0/5 is up, line protocol is up (connected)
  Half-duplex, 100Mb/s, media type is 10/100/1000BaseTX
  ...
     1834 input errors, 1790 CRC, 0 frame, 0 overrun, 0 ignored
     0 output errors, 0 collisions, 1 interface resets
     0 babbles, 412 late collision, 0 deferred
```

The interface is up/up, so a quick check would miss the problem. The evidence is in the counters: the port runs **half duplex** with rising **CRC errors** and **late collisions**. The server was configured for 100 Mb/s full duplex by hand, while the switch port was left on auto. When one side is fixed and the other is auto, auto-negotiation fails and the auto side falls back to half duplex. The fix is to set both sides to auto, or both sides to the same fixed values.

> **Note**
>
> This example is typical output from a physical switch, written for teaching. Virtual NICs in PNETLab do not reproduce duplex mismatches.

## 4.7 Common mistakes

| Mistake | Why it is wrong |
|---|---|
| Treating administratively down as a cable fault | It is a configuration state. The fix is no shutdown, not a new cable |
| Stopping at up/up | A link can be up/up and still have rising CRC errors or late collisions |
| Panicking at non-zero counters | Old counts may be from boot or past events. Clear the counters and check whether they rise |
| Hard-coding speed and duplex on one side only | The auto side falls back to half duplex: a duplex mismatch |
| Trusting speed and duplex columns in a virtual lab | Virtual NICs report auto values that real hardware would not |

## 4.8 Check your understanding

1. What does notconnect mean in show interfaces status, and how is it different from disabled?
2. In show interfaces, what is the bia, and why does every switch port have its own MAC address?
3. Which two counters point most strongly to a duplex mismatch?
4. R1 Gi0/0 shows 1 lost carrier. Is this a fault? How would you check?
5. Why did R1 log no LINEPROTO message when Gi0/2 was enabled without a cable?
6. Name the log message produced by the shutdown command, and give its severity level.

---

[← Initial Configuration and IP Addressing](03-initial-configuration.md) · [Contents](../README.md#contents) · [Switching and MAC Address Learning →](05-switching-and-mac-learning.md)
