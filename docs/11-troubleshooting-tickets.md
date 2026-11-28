# Troubleshooting Scenarios

**This chapter covers the following topics:**

- A structured troubleshooting method
- Ticket 1: a router interface shut down
- Ticket 2: a wrong default gateway
- Ticket 3: a wrong subnet mask hidden by Proxy ARP
- Ticket 4: a switch port shut down
- Evaluating an AI assistant's recommendation

Building a network is half of the job. The other half is finding out why it stopped working. In this chapter, four faults were created on purpose and solved from evidence, using everything from Chapters 3 to 10. Each ticket follows the same five steps.

## 11.1 The troubleshooting method

| Step | Question | Typical tools |
|---|---|---|
| 1. Define the symptom | What exactly fails, from where, to where? | ping, trace, the user's description |
| 2. Collect evidence | What do the devices say? | show ip interface brief, show ip route, show arp, show interfaces status, show logging |
| 3. Find the cause | Which single fact explains every symptom? | Compare the evidence with the design (addressing plan, cabling table) |
| 4. Fix | What is the smallest correct change? | One configuration change at a time |
| 5. Verify | Does it work now, and did nothing else break? | Repeat the original test; check the logs |

Two strategies help to choose where to start. **Bottom-up** starts at Layer 1 (is the interface up?) and moves up. **Divide and conquer** starts with a ping: if the local gateway answers but the remote host does not, the fault is beyond the gateway. Most engineers ping first, then go up or down the layers.

> **KEY TOPIC  ·  Write the cause as evidence**
>
> Every ticket should end with one sentence: "The cause was **X**, because the evidence showed **Y**." If you cannot complete the sentence, you have not found the cause yet.

## 11.2 Ticket 1: LAN A cannot reach LAN B

**Example 11-1  The fault (applied on R1)**

```text
R1(config)# interface gigabitEthernet0/1
R1(config-if)# shutdown
```

### Symptom and evidence

![Figure 11-1  PC1 cannot reach PC3: 100% loss](../images/fig-11-01.png)

*Figure 11-1  PC1 cannot reach PC3: 100% loss*

![Figure 11-2  Gi0/1 is administratively down, and LAN B's routes have disappeared](../images/fig-11-02.png)

*Figure 11-2  Gi0/1 is administratively down, and LAN B's routes have disappeared*

show ip interface brief shows Gi0/1 as **administratively down / down**. show ip route no longer contains **C 192.168.20.0/24** or **L 192.168.20.1/32**: a connected route exists only while its interface is up/up (Chapter 8). R1 has no route to LAN B, so it drops PC1's packets and returns ICMP unreachable messages, which VPCS shows as timeouts.

### Evaluating an AI recommendation

An AI assistant, given only the symptom, recommended: *"The cable between R1 and SW2 is faulty. Replace it."*

> **Model answer**
>
> The recommendation is **wrong**. **administratively down** is a configuration state, created by the shutdown command; a faulty cable produces **down / down** and a %LINK-3-UPDOWN message instead. Replacing the cable would waste time and change nothing. The correct fix is **no shutdown** on Gi0/1.

### Fix and verification

![Figure 11-3  After no shutdown: Layer 1 up, Layer 2 up, and both LAN B routes return](../images/fig-11-03.png)

*Figure 11-3  After no shutdown: Layer 1 up, Layer 2 up, and both LAN B routes return*

![Figure 11-4  PC1 reaches PC3 again with ttl=63](../images/fig-11-04.png)

*Figure 11-4  PC1 reaches PC3 again with ttl=63*

> **Cause statement**
>
> The cause was R1 Gi0/1 being shut down by configuration, because show ip interface brief showed it as administratively down and the connected route to 192.168.20.0/24 was missing from the routing table.

## 11.3 Ticket 2: PC3 reaches only its own LAN

**Example 11-2  The fault (applied on PC3)**

```text
PC3> ip 192.168.20.11/24 192.168.20.254
```

![Figure 11-5  PC3 reaches R1 Gi0/1 but not PC1](../images/fig-11-05.png)

*Figure 11-5  PC3 reaches R1 Gi0/1 but not PC1*

![Figure 11-6  The wrong gateway, the missing ARP entry, the fix and the successful test](../images/fig-11-06.png)

*Figure 11-6  The wrong gateway, the missing ARP entry, the fix and the successful test*

PC3 can reach 192.168.20.1 because that address is in its **own subnet**: PC3 sends ARP for it directly and never uses the gateway. To reach 192.168.10.11, PC3 must send the packet to its gateway, **192.168.20.254**, which does not exist. PC3's ARP request for it gets no answer, so the packet never leaves PC3. The ARP cache proves it: it holds 192.168.20.1 (from the first ping) but **no entry for 192.168.20.254**.

> **KEY TOPIC  ·  The wrong-gateway pattern**
>
> Local traffic works; traffic to every other network fails. When a user says "I can reach the printer but not the internet", check the default gateway first.

> **Cause statement**
>
> The cause was a wrong default gateway on PC3, because show ip showed gateway 192.168.20.254, an address that does not exist, and the ARP cache contained no entry for it.

## 11.4 Ticket 3: a hidden fault

This ticket shows the most dangerous kind of fault: one that does not cause a failure.

**Example 11-3  The fault (applied on PC1)**

```text
PC1> ip 192.168.10.11/16 192.168.10.1
```

![Figure 11-7  With a /16 mask, PC1 still reaches PC3](../images/fig-11-07.png)

*Figure 11-7  With a /16 mask, PC1 still reaches PC3*

![Figure 11-8  PC1's ARP cache holds PC3's IP address with R1's MAC address](../images/fig-11-08.png)

*Figure 11-8  PC1's ARP cache holds PC3's IP address with R1's MAC address*

![Figure 11-9  Proxy ARP is enabled on R1 Gi0/0 (the default)](../images/fig-11-09.png)

*Figure 11-9  Proxy ARP is enabled on R1 Gi0/0 (the default)*

### What happened

1. With a /16 mask, PC1 believes 192.168.20.11 is in its own network (192.168.0.0/16), so it does not use its gateway.
2. PC1 sends an ARP broadcast for 192.168.20.11 itself. PC3 never receives it, because R1 stops broadcasts (Chapter 10).
3. R1 has a route to 192.168.20.0/24 on another interface, so it answers on PC3's behalf with **its own** Gi0/0 MAC address. This is **Proxy ARP**.
4. PC1 sends its frames to R1, R1 routes them, and the ping succeeds.

The evidence is the ARP entry **192.168.20.11 at 50:3b:b6:00:01:00**: a remote IP address mapped to the router's MAC address. A correctly configured host never has an ARP entry for a host in another network (Chapter 7).

### Proving it: Proxy ARP disabled

**Example 11-4  Disabling Proxy ARP and testing again**

```text
R1(config)# interface gigabitEthernet0/0
R1(config-if)# no ip proxy-arp
PC1> clear arp
PC1> ping 192.168.20.11 -c 2
```

![Figure 11-10  Proxy ARP disabled on R1 Gi0/0](../images/fig-11-11.png)

*Figure 11-10  Proxy ARP disabled on R1 Gi0/0*

![Figure 11-11  The same wrong mask now causes 100% loss](../images/fig-11-12.png)

*Figure 11-11  The same wrong mask now causes 100% loss*

![Figure 11-12  Proxy ARP restored](../images/fig-11-13.png)

*Figure 11-12  Proxy ARP restored*

| Proxy ARP on R1 | PC1 with the wrong /16 mask | Result |
|---|---|---|
| Enabled (default) | ARPs for PC3; R1 answers for it | Works; the fault is hidden |
| Disabled | ARPs for PC3; nobody answers | Fails |

### Why a hidden fault matters

Suppose Himalaya Traders adds subnets for servers (192.168.30.0/24), printers (192.168.40.0/24) and phones (192.168.50.0/24), and PC1 talks to five devices in them. With the correct /24 mask, PC1 sends **one** ARP request (for its gateway) and stores **one** entry. With the /16 mask, PC1 believes all of 192.168.x.x is local and sends **one ARP broadcast for every remote device**. R1 answers each one, and PC1's cache fills with entries that all carry R1's MAC address. Multiply this by 200 PCs and the LAN carries thousands of unnecessary broadcasts. Then, when someone disables Proxy ARP as a security measure, every PC with the wrong mask loses access to the other subnets at the same moment, although nobody changed the PCs.

> **KEY TOPIC  ·  It works is not the same as it is correct**
>
> Verify the configuration against the design, not only the result of a ping. Several entries with the same router MAC address in a host's ARP cache are the warning sign of a mask that is too large.

> **Best practice**
>
> Many organisations disable Proxy ARP (**no ip proxy-arp**) on router interfaces, so that addressing mistakes appear immediately instead of months later.

### Fix

![Figure 11-13  PC1 restored to the /24 mask](../images/fig-11-10.png)

*Figure 11-13  PC1 restored to the /24 mask*

> **Cause statement**
>
> The cause was a /16 mask on PC1, because show arp showed PC3's address mapped to R1's MAC address, and the ping failed as soon as Proxy ARP was disabled.

## 11.5 Ticket 4: PC3 is offline

**Example 11-5  The fault (applied on SW2)**

```text
SW2(config)# interface gigabitEthernet0/1
SW2(config-if)# shutdown
```

![Figure 11-14  PC1 cannot reach PC3](../images/fig-11-14.png)

*Figure 11-14  PC1 cannot reach PC3*

![Figure 11-15  SW2 Gi0/1 (PC3) is disabled; the first log search returned nothing](../images/fig-11-15.png)

*Figure 11-15  SW2 Gi0/1 (PC3) is disabled; the first log search returned nothing*

show interfaces status shows PC3's port as **disabled**: shut down by configuration. The first log search, **show logging | include gig0/1**, returned nothing: log messages always use the full interface name (GigabitEthernet0/1), and include matches exact, case-sensitive text.

![Figure 11-16  After no shutdown, Gi0/1 is connected again](../images/fig-11-16.png)

*Figure 11-16  After no shutdown, Gi0/1 is connected again*

**Example 11-6  Reading the history of the port**

```text
SW2# show logging | include 0/1
```

![Figure 11-17  The complete history of Gi0/1, with timestamps](../images/fig-11-17.png)

*Figure 11-17  The complete history of Gi0/1, with timestamps*

| Time | Message | Meaning |
|---|---|---|
| 06:19:23–25 | LINK-5-CHANGED reset, then line protocol and link up | The switch booted and the port came up |
| 15:02:14 | LINK-5-CHANGED administratively down | A person shut the port down (severity 5) |
| 15:02:15 | LINEPROTO-5-UPDOWN down | Layer 2 followed one second later |
| 15:04:35 | LINK-3-UPDOWN up | no shutdown: Layer 1 up |
| 15:04:36 | LINEPROTO-5-UPDOWN up | Layer 2 up; outage lasted 2 minutes 21 seconds |

show interfaces status answers **what the state is now**. show logging answers **what happened, when, and whether a person or the physical link caused it**. In a real ticket, the timestamp can be matched with the user's complaint, and a **SYS-5-CONFIG_I** message shows who changed the configuration.

> **Real-world practice**
>
> Send logs to a central syslog server and synchronise every device with NTP, so that events from different devices can be compared on one timeline. The local log buffer is small and is lost at reload.

> **Cause statement**
>
> The cause was SW2 Gi0/1 being shut down by configuration, because show interfaces status showed it as disabled and the log recorded LINK-5-CHANGED administratively down at 15:02:14.

## 11.6 Summary of the tickets

| Ticket | Fault | Symptom | Key evidence | Fix |
|---|---|---|---|---|
| 1 | R1 Gi0/1 shutdown | LAN A cannot reach LAN B | administratively down; C and L routes missing | no shutdown |
| 2 | Wrong gateway on PC3 | Local works, remote fails | Gateway .254; no ARP entry for it | Correct gateway |
| 3 | /16 mask on PC1 | Nothing, while Proxy ARP hides it | Remote IP mapped to R1's MAC in the ARP cache | Correct mask |
| 4 | SW2 Gi0/1 shutdown | PC3 unreachable | disabled; LINK-5-CHANGED in the log | no shutdown |

## 11.7 Check your understanding

1. List the five troubleshooting steps used in this chapter.
2. In Ticket 1, why was "replace the cable" the wrong recommendation? Which line of output proves it?
3. Why could PC3 reach 192.168.20.1 with a wrong default gateway, but not PC1?
4. Explain how Proxy ARP hid the wrong mask in Ticket 3, and what evidence revealed it.
5. Why did show logging | include gig0/1 return nothing?
6. What two questions does show logging answer that show interfaces status cannot?

---

[← Broadcast Domains](10-broadcast-domains.md) · [Contents](../README.md#contents) · [Common Mistakes and FAQ →](12-common-mistakes-and-faq.md)
