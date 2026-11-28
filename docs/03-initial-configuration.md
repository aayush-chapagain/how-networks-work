# Initial Configuration and IP Addressing

**This chapter covers the following topics:**

- The default state of router and switch interfaces
- Checking whether a multilayer switch is routing
- Configuring hostnames and interface descriptions
- Assigning IPv4 addresses and enabling router interfaces
- Configuring hosts and testing first connectivity

This chapter takes every device from its factory state to a working, documented configuration. Each step shows the commands to enter and then a figure from the lab that proves the result.

## 3.1 The router's default state

Before configuring anything, check R1's interfaces.

**Example 3-1  Displaying the router's interfaces**

```text
R1# show ip interface brief
```

![Figure 3-1  R1 before configuration: every interface is unassigned and administratively down](../images/fig-03-01.png)

*Figure 3-1  R1 before configuration: every interface is unassigned and administratively down*

| Column | Meaning |
|---|---|
| IP-Address | The IPv4 address on the interface; unassigned means none is configured |
| Method | How the address was set: manual (typed by an administrator), DHCP, or unset |
| Status | Layer 1 state. administratively down means the shutdown command is applied |
| Protocol | Layer 2 state: whether the data link is working |

> **KEY TOPIC  ·  Default interface states**
>
> Cisco **router** interfaces are administratively down by default and must be enabled with **no shutdown**. Cisco **switch** ports are enabled by default.

## 3.2 Checking whether the switches are routing

IOSvL2 is a multilayer switch image: it can switch frames and route packets. Check its routing state first. (The prompts in the figures already show the hostnames SW1 and SW2, which you set in Section 3.3; the order of these two steps does not matter.)

**Example 3-2  Checking IP routing on a multilayer switch**

```text
SW1# show running-config | include ip routing
SW1# show ip route
```

![Figure 3-2  SW1: no "no ip routing" line, and a routing table is displayed](../images/fig-03-02.png)

*Figure 3-2  SW1: no "no ip routing" line, and a routing table is displayed*

![Figure 3-3  SW2 shows the same result](../images/fig-03-03.png)

*Figure 3-3  SW2 shows the same result*

Two clues show that IP routing is **enabled** on this image:

- The filter returned no line. IOS hides commands that are at their default value, so an enabled **ip routing** is not displayed. Only a non-default **no ip routing** would appear.
- **show ip route** printed a routing table with its codes and "Gateway of last resort is not set". With routing disabled, the switch prints "Default gateway is not set" instead.

In this lab the switches must work as pure Layer 2 access switches, and R1 must perform all routing. Disable routing on both switches so that their behaviour matches a standard access switch.

**Example 3-3  Disabling IP routing on SW1 (repeat on SW2)**

```text
SW1(config)# no ip routing
SW1(config)# end
SW1# show ip route
SW1# show running-config | include ip routing
```

![Figure 3-4  SW1 after no ip routing: the switch now shows only a default gateway](../images/fig-03-04.png)

*Figure 3-4  SW1 after no ip routing: the switch now shows only a default gateway*

![Figure 3-5  SW2 after no ip routing](../images/fig-03-05.png)

*Figure 3-5  SW2 after no ip routing*

| Check | Routing enabled (default on IOSvL2) | Routing disabled |
|---|---|---|
| show running-config \| include ip routing | No output (default is hidden) | no ip routing |
| show ip route | Routing table with codes and "Gateway of last resort" | Default gateway is not set |
| Behaviour | Can route between SVIs and routed ports | Switches frames only; acts like a host for its own management traffic |

> **KEY TOPIC  ·  Routing off means a default gateway**
>
> When IP routing is disabled, a switch ignores routes for its own traffic. If you later give it a management address (interface vlan 1), configure **ip default-gateway** *router-address* so that it can reach other subnets.

> **Note**
>
> The default differs between platforms: many Catalyst access switches ship with IP routing disabled, while this IOSvL2 image has it enabled. Always verify the device in front of you instead of assuming the default.

## 3.3 Configuring the switches

Give each switch a hostname and describe every connected port. Descriptions are documentation that lives on the device: anyone reading **show** output can see what each port connects to.

**Example 3-4  SW1 hostname and port descriptions**

```text
Switch(config)# hostname SW1
SW1(config)# interface gig0/0
SW1(config-if)# description UPLINK-TO-R1-Gi0/0
SW1(config-if)# interface gig0/1
SW1(config-if)# description PC1
SW1(config-if)# interface gig0/2
SW1(config-if)# description PC2
SW1(config-if)# end
SW1# show interfaces description
```

![Figure 3-6  SW1 port descriptions; the three connected ports are up/up](../images/fig-03-06.png)

*Figure 3-6  SW1 port descriptions; the three connected ports are up/up*

**Example 3-5  SW2 hostname and port descriptions**

```text
Switch(config)# hostname SW2
SW2(config)# interface gig0/0
SW2(config-if)# description UPLINK-TO-R1-Gi0/1
SW2(config-if)# interface gig0/1
SW2(config-if)# description PC3
SW2(config-if)# end
SW2# show interfaces description
```

![Figure 3-7  SW2 port descriptions](../images/fig-03-07.png)

*Figure 3-7  SW2 port descriptions*

The connected switch ports are already **up/up** without any extra command, because switch ports are enabled by default. Unused ports show **down/down** because nothing is connected to them.

> **Best practice**
>
> Write uplink descriptions as **direction, remote device and remote port**, for example UPLINK-TO-R1-Gi0/0. During an outage this tells an engineer exactly where to look without opening the topology.

## 3.4 Configuring R1

**Example 3-6  Addressing and enabling R1's LAN interfaces**

```text
Router(config)# hostname R1
R1(config)# interface gig0/0
R1(config-if)# description LAN-A-TO-SW1-Gi0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# interface gig0/1
R1(config-if)# description LAN-B-TO-SW2-Gi0/0
R1(config-if)# ip address 192.168.20.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
```

![Figure 3-8  R1 interface configuration and the log messages it produces](../images/fig-03-08.png)

*Figure 3-8  R1 interface configuration and the log messages it produces*

Each **no shutdown** produces two log messages, one second apart. Together they show the layers coming up in order:

| Message | Layer | Meaning |
|---|---|---|
| %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up | 1 | The physical link is up: a signal is present on the cable |
| %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up | 2 | The data link is working |
| %SYS-5-CONFIG_I: Configured from console by console | — | The configuration was changed from the console; useful for change tracking |

**Example 3-7  Verifying R1**

```text
R1# show ip interface brief
R1# show interfaces description
```

![Figure 3-9  R1 Gi0/0 and Gi0/1 are up/up with manually assigned addresses](../images/fig-03-09.png)

*Figure 3-9  R1 Gi0/0 and Gi0/1 are up/up with manually assigned addresses*

Gi0/0 and Gi0/1 are **up/up** and show the method **manual**. Gi0/2 and Gi0/3 remain **admin down**, which is good security practice: unused interfaces should stay shut down.

## 3.5 Configuring the hosts

VPCS sets the address, prefix length and default gateway in one command: **ip** *address/prefix gateway*.

**Example 3-8  Host addressing**

```text
PC1> ip 192.168.10.11/24 192.168.10.1
PC1> show ip

PC2> ip 192.168.10.12/24 192.168.10.1
PC2> show ip

PC3> ip 192.168.20.11/24 192.168.20.1
PC3> show ip
```

![Figure 3-10  PC1 address, gateway and MAC address](../images/fig-03-10.png)

*Figure 3-10  PC1 address, gateway and MAC address*

![Figure 3-11  PC2](../images/fig-03-11.png)

*Figure 3-11  PC2*

![Figure 3-12  PC3](../images/fig-03-12.png)

*Figure 3-12  PC3*

| Host | IPv4 address | Gateway | MAC address |
|---|---|---|---|
| PC1 | 192.168.10.11/24 | 192.168.10.1 | 00:50:79:66:00:04 |
| PC2 | 192.168.10.12/24 | 192.168.10.1 | 00:50:79:66:00:05 |
| PC3 | 192.168.20.11/24 | 192.168.20.1 | 00:50:79:66:00:06 |

> **Note**
>
> The message **checking for duplicates** means VPCS sends an ARP for its own new address before using it. If another device answers, the address is already in use. You will study this behaviour in Chapter 7.
>
> VPCS reports an MTU of 9000 bytes. This is a VPCS setting and does not affect the lab; standard Ethernet uses an MTU of 1500 bytes.

## 3.6 First connectivity test

Test each host's path to its own default gateway. This proves Layers 1–3 inside each LAN before any traffic crosses the router.

**Example 3-9  Testing the default gateways**

```text
PC1> ping 192.168.10.1
PC3> ping 192.168.20.1
```

![Figure 3-13  PC1 reaches its gateway, R1 Gi0/0](../images/fig-03-13.png)

*Figure 3-13  PC1 reaches its gateway, R1 Gi0/0*

![Figure 3-14  PC3 reaches its gateway, R1 Gi0/1](../images/fig-03-14.png)

*Figure 3-14  PC3 reaches its gateway, R1 Gi0/1*

Both hosts receive four replies with 0% loss. The replies carry **ttl=255**, the value Cisco IOS uses when it answers a ping, unchanged because no router is between each host and its gateway.

## 3.7 Saving the configuration

**Example 3-10  Saving the configuration**

```text
R1# copy running-config startup-config
SW1# copy running-config startup-config
SW2# copy running-config startup-config
PC1> save
```

The running configuration lives in RAM and is lost at reload. **copy running-config startup-config** writes it to NVRAM so it survives a restart. Run **save** on each VPCS host as well.

## 3.8 Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Forgetting no shutdown on a router interface | Interface stays administratively down; hosts cannot reach the gateway | Enter no shutdown under the interface |
| Wrong subnet mask on a host or router | Some addresses in the LAN are unreachable | Use the mask from the addressing plan (/24 = 255.255.255.0) |
| Wrong default gateway on a host | The host reaches its own LAN but no other network | Set the gateway to the router interface in the host's subnet |
| Configuring the address on the wrong router interface | The interface is up but the LAN cannot reach it | Check the cabling table and show interfaces description |
| Not saving the configuration | Everything is lost after a reload | copy running-config startup-config |

## 3.9 Check your understanding

1. Why were R1's interfaces administratively down while the switch ports came up on their own?
2. Which log message shows that Layer 1 is up, and which shows Layer 2?
3. How can you tell from show running-config whether IP routing is disabled on a multilayer switch, and why is nothing shown when it is enabled?
4. After no ip routing, what does show ip route display, and which command would a switch then need to reach other subnets?
5. What is PC3's default gateway, and why is it not 192.168.10.1?
6. Why does the ping from PC1 to R1 show ttl=255?

---

[← Building the Topology](02-building-the-topology.md) · [Contents](../README.md#contents) · [Verifying the Physical Layer →](04-physical-layer.md)
