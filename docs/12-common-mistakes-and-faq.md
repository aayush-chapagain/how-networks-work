# Common Mistakes and FAQ

**This chapter covers the following topics:**

- The most common mistakes in this lab, in one place
- Questions that came up while the lab was built, with answers

This chapter collects the mistakes and questions from the whole lab. Many of the questions were asked while the lab was being built; they are the questions your students are most likely to ask too.

## 12.1 Common mistakes

| Area | Mistake | Correct understanding | See |
|---|---|---|---|
| Interfaces | Forgetting no shutdown on a router | Router interfaces are administratively down by default; switch ports are enabled | 3.1 |
| Interfaces | Treating administratively down as a cable fault | It is a configuration state; the fix is no shutdown | 4.5, 11.2 |
| Interfaces | Stopping at up/up | Check the error counters too: CRC and late collisions | 4.3 |
| Switching | Saying a switch learns from the destination MAC | It learns from the source and forwards by the destination | 5.1 |
| Switching | Expecting remote hosts' MACs in the MAC table | A router ends the LAN; only its interface MAC is learned | 5.4 |
| ARP | Thinking a host ARPs for a remote host | It ARPs for its default gateway | 7.2 |
| ARP | Treating .!!!! as a fault | Normal Cisco behaviour while ARP resolves | 7.3 |
| Routing | Thinking stars in a traceroute mean a broken path | Cross-check with ping; the destination may ignore UDP probes | 8.2 |
| Routing | Thinking routers change IP addresses | Only NAT does; routers change MACs, TTL and checksum | 9.2 |
| Broadcasts | Thinking a switch stops broadcasts | Only routers and VLANs separate broadcast domains | 10.1 |
| Addressing | Wrong default gateway | Local traffic works, remote traffic fails | 11.3 |
| Addressing | Mask too large, hidden by Proxy ARP | It works is not the same as it is correct | 11.4 |
| CLI | Using a short interface name with include | Logs use full names, and include is case-sensitive | 11.5 |
| Method | Accepting an explanation without a test | Measure, test one change, and decide from evidence | 6.6 |

## 12.2 Frequently asked questions

**Q1. Is IP routing disabled by default on a multilayer switch?**

It depends on the platform. On this IOSvL2 image it was **enabled**: show running-config showed no "no ip routing" line, and show ip route displayed a routing table. Many physical Catalyst access switches ship with it disabled. Always verify. In this lab it was disabled with **no ip routing**, so the switches work as pure Layer 2 switches (Section 3.2).

**Q2. Why did R1's MAC address return to the MAC table after I cleared it?**

R1 sends an Ethernet keepalive every 10 seconds and CDP every 60 seconds. SW1 learns R1's MAC address from the source field of those frames (Sections 5.3 and 6.2).

**Q3. Why is the destination of R1's keepalive its own MAC address?**

The keepalive (Configuration Test Protocol, EtherType 0x9000) tests that the interface can transmit. It is addressed to itself, carries Function Reply, and the switch filters it because the destination is on the arrival port (Section 6.2).

**Q4. Why are there 40 bytes of zeros in the keepalive and ARP frames?**

Ethernet frames must be at least 64 bytes including the FCS. Small messages are padded with zeros to reach the minimum (Sections 5.5 and 6.2).

**Q5. Why does VPCS show 0% loss while Cisco shows .!!!! after the ARP cache is cleared?**

VPCS waits for ARP to finish before sending the first ping. Cisco IOS does not hold the packet that triggered ARP, so the first echo times out (Section 7.3).

**Q6. Is ARP a Layer 2 or a Layer 3 protocol?**

ARP is carried directly in Ethernet (EtherType 0x0806) with no IP header, but it serves Layer 3 by mapping IP addresses to MAC addresses. It is often called Layer 2.5; RFC 1122 places it in the Link layer (Chapter 7).

**Q7. Why does clear arp-cache not leave the cache empty?**

R1 immediately sends gratuitous ARPs for its own addresses and unicast refresh requests to the hosts it knew, and the replies refill the cache (Section 7.4).

**Q8. Why is the TTL 255 from R1 but 64 from the PCs?**

The starting TTL depends on the operating system: Cisco IOS uses 255, VPCS and Linux use 64, Windows uses 128. Each router reduces it by 1 (Sections 5.3 and 8.3).

**Q9. What is the difference between notconnect and disabled?**

notconnect means the port is enabled but there is no signal. disabled means the port is shut down by configuration, whatever the cable state (Sections 4.1 and 11.5).

**Q10. What is the bia in show interfaces?**

The burned-in address: the MAC address programmed into the hardware. The address line shows the MAC currently used, which can be changed (Section 4.2).

**Q11. Which counters show a duplex mismatch?**

Late collisions on the half-duplex side, and CRC errors and runts on the full-duplex side (Section 4.6).

**Q12. Why did show logging | include gig0/1 show nothing?**

Log messages use the full interface name, GigabitEthernet0/1, and include matches exact, case-sensitive text. Use include 0/1 (Section 11.5).

**Q13. Why did R1's traceroute show only stars when ping worked?**

Cisco traceroute uses UDP probes and expects ICMP Port Unreachable from the destination. VPCS does not send it. The capture showed the probes arriving with no reply (Section 8.2).

**Q14. How do I stop a traceroute that will not end?**

Press Ctrl+Shift+6. Some browser consoles do not pass this key combination; use a native terminal, or limit the traceroute with probe, timeout and ttl (Section 8.2).

**Q15. Why does VPCS show timeouts for 8.8.8.8 although R1 sends host unreachable?**

The ICMP messages arrive (the capture proves it), but this VPCS version does not display them (Section 8.4).

**Q16. What are the unknown protocol drops on R1?**

Frames for protocols R1 does not run. Three hypotheses (BPDUs, DTP, IPv6 from the capture interface) were tested and rejected; the counter stays at 0 in steady state, so there is no current fault (Section 6.6).

**Q17. Why does Wireshark show Private_66:00:04?**

Wireshark replaces the first three bytes of a MAC address (the OUI) with the registered vendor name. VPCS uses 00:50:79, which is registered as Private (Section 5.5).

**Q18. What is CEF and why should I care?**

Cisco Express Forwarding prepares a forwarding table (FIB) from the routing table and ready-made Layer 2 headers (adjacencies) from ARP, so packets are forwarded without per-packet lookups. A missing adjacency can stop traffic even when the route exists (Section 8.5).

---

[← Troubleshooting Scenarios](11-troubleshooting-tickets.md) · [Contents](../README.md#contents) · [Review Questions and Answers →](13-review-questions.md)
