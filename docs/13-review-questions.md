# Review Questions and Answers

**This chapter covers the following topics:**

- 25 exam-style questions covering the whole lab
- Answer key with short explanations

Answer all the questions before you read the answer key. Each explanation points to the idea you should review if you chose a different answer.

## 13.1 Questions

**1.** Which log message shows that Layer 1 of an interface has come up?

a) %LINEPROTO-5-UPDOWN  b) %LINK-3-UPDOWN  c) %SYS-5-CONFIG_I  d) %LINK-5-CHANGED

**2.** A router interface shows administratively down / down. What is the most likely cause?

a) A faulty cable  b) A duplex mismatch  c) The shutdown command  d) A wrong IP address

**3.** What does notconnect mean in show interfaces status?

a) The port is shut down  b) The port is enabled but has no signal  c) The port is a trunk  d) The port is err-disabled

**4.** Which counters point most strongly to a duplex mismatch?

a) Giants and throttles  b) Output drops  c) Late collisions and CRC errors  d) Interface resets

**5.** From which field does a switch learn MAC addresses?

a) Destination MAC  b) Source MAC  c) Source IP  d) EtherType

**6.** A switch receives a frame for a MAC address that is not in its table. What does it do?

a) Drops it  b) Sends it to the router  c) Floods it out of all ports in the VLAN except the arrival port  d) Sends an ARP request

**7.** What is the default MAC address aging time on a Cisco switch?

a) 60 seconds  b) 300 seconds  c) 4 hours  d) 24 hours

**8.** PC1 (192.168.10.11/24) pings 192.168.20.11. For which address does PC1 send an ARP request?

a) 192.168.20.11  b) 192.168.10.1  c) 192.168.20.1  d) 255.255.255.255

**9.** In a gratuitous ARP, which statement is true?

a) It is sent to a unicast address  b) The sender IP and target IP are the same  c) The sender IP is 0.0.0.0  d) It is always a request

**10.** Which protocol uses destination MAC 01:00:0c:cc:cc:cc?

a) STP  b) CDP  c) ARP  d) LLDP

**11.** How often does a switch send Configuration BPDUs by default?

a) Every 2 seconds  b) Every 10 seconds  c) Every 30 seconds  d) Every 60 seconds

**12.** In show ip route, what does an L route represent?

a) A route learned by LISP  b) The router's own interface address (/32)  c) A static route  d) A default route

**13.** What is the administrative distance of a connected route?

a) 0  b) 1  c) 90  d) 110

**14.** A VPCS host pings a VPCS host on the other side of one router. What TTL appears in the replies?

a) 64  b) 63  c) 255  d) 254

**15.** Which fields does a router change in a forwarded IPv4 packet (without NAT)?

a) Source and destination IP  b) TTL and header checksum  c) Total length  d) ICMP sequence number

**16.** A packet crosses R1 from LAN A to LAN B. What is the source MAC address on LAN B?

a) PC1's MAC  b) R1 Gi0/0's MAC  c) R1 Gi0/1's MAC  d) PC3's MAC

**17.** Cisco IOS traceroute sends which kind of probe?

a) ICMP echo  b) UDP to high port numbers  c) TCP SYN  d) ARP

**18.** R1 has no route to 8.8.8.8. What does it send back to the sender?

a) Nothing  b) ICMP Time Exceeded  c) ICMP Destination Unreachable  d) A TCP reset

**19.** Which CEF table contains ready-made Layer 2 headers?

a) RIB  b) FIB  c) Adjacency table  d) MAC address table

**20.** How many broadcast domains does this lab have?

a) 1  b) 2  c) 3  d) 5

**21.** How many collision domains does this lab have?

a) 2  b) 3  c) 5  d) 7

**22.** What is the default setting that protects against Smurf attacks on Cisco routers?

a) ip proxy-arp  b) no ip directed-broadcast  c) no cdp run  d) ip cef

**23.** PC3 can ping its gateway but not PC1. What is the most likely cause?

a) Wrong default gateway on PC3  b) R1 Gi0/0 is shut down  c) Wrong mask on PC1  d) SW2 port is disabled

**24.** A host's ARP cache has several remote IP addresses, all with the router's MAC address. What does this suggest?

a) Normal operation  b) A subnet mask that is too large, hidden by Proxy ARP  c) A duplex mismatch  d) A routing loop

**25.** An AI assistant says "replace the cable" for an interface shown as administratively down. What is the correct response?

a) Replace the cable  b) Reboot the router  c) Reject the advice and apply no shutdown  d) Change the IP address

## 13.2 Answer key

| No. | Answer | Explanation |
|---|---|---|
| 1 | b | LINK messages report Layer 1; LINEPROTO reports the line protocol (Layer 2). |
| 2 | c | administratively down is created only by the shutdown command. |
| 3 | b | disabled would mean shut down by configuration. |
| 4 | c | The half-duplex side counts late collisions; the full-duplex side counts CRC errors and runts. |
| 5 | b | It learns from the source and forwards by the destination. |
| 6 | c | Unknown unicast frames are flooded. |
| 7 | b | The ARP timeout on a Cisco router is 4 hours. |
| 8 | b | A host sends ARP for its default gateway when the destination is in another network. |
| 9 | b | An ARP probe uses sender IP 0.0.0.0. |
| 10 | b | STP uses 01:80:c2:00:00:00; LLDP uses 01:80:c2:00:00:0e. |
| 11 | a | The Hello Time is 2 seconds. |
| 12 | b | C is the connected network; L is the local interface address. |
| 13 | a | Static is 1, EIGRP 90, OSPF 110. |
| 14 | b | VPCS starts at 64; one router reduces it by 1. |
| 15 | b | The router also builds a new Ethernet header with new MAC addresses. |
| 16 | c | The router uses the MAC of its outgoing interface. |
| 17 | b | The destination must answer with ICMP Port Unreachable. |
| 18 | c | Type 3; Cisco IOS used code 1 (host unreachable) in this lab. |
| 19 | c | The adjacency table is built from the ARP cache. |
| 20 | b | One per router interface in use: LAN A and LAN B. |
| 21 | c | One per link: five links. |
| 22 | b | Directed broadcast forwarding has been disabled by default since IOS 12.0. |
| 23 | a | Local traffic works; only traffic to other networks needs the gateway. (b would also be possible: check R1.) |
| 24 | b | With a correct mask, a host has only the gateway's entry for remote destinations. |
| 25 | c | Always check a recommendation against the evidence. |

---

[← Common Mistakes and FAQ](12-common-mistakes-and-faq.md) · [Contents](../README.md#contents) · [Command Reference →](appendix-a-command-reference.md)
