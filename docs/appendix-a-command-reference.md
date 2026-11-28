# Command Reference

Every command used in this lab, grouped by task.

## A.1 Configuration

| Command | Device | Purpose |
|---|---|---|
| hostname name | IOS | Set the device name |
| interface type number | IOS | Enter interface configuration mode |
| description text | IOS | Document what the interface connects to |
| ip address address mask | Router | Assign an IPv4 address |
| shutdown / no shutdown | IOS | Disable / enable an interface |
| no ip routing | Multilayer switch | Disable IP routing; the switch works at Layer 2 only |
| switchport mode access | Switch | Make the port a static access port |
| switchport nonegotiate | Switch | Stop sending DTP on the port |
| mac address-table aging-time seconds | Switch | Change the MAC aging time (no form restores 300) |
| no ip proxy-arp / ip proxy-arp | Router | Disable / enable Proxy ARP on an interface |
| copy running-config startup-config | IOS | Save the configuration to NVRAM |
| ip address/prefix gateway | VPCS | Set the host address, mask and gateway |
| save | VPCS | Save the host configuration |

## A.2 Verification

| Command | Device | Shows |
|---|---|---|
| show ip interface brief | IOS | Addresses and Layer 1 / Layer 2 status of all interfaces |
| show interfaces description | IOS | Status and description of every interface |
| show interfaces status | Switch | connected / notconnect / disabled, VLAN, duplex, speed |
| show interfaces interface | IOS | Detailed status, MAC address, MTU, counters |
| show interfaces interface switchport | Switch | Administrative mode and trunk negotiation |
| show controllers interface | IOS | Hardware and driver view of the interface |
| show mac address-table [dynamic \| address mac \| interface int \| count \| aging-time] | Switch | The MAC address table and its settings |
| show ip arp / show arp | Router / VPCS | The ARP cache |
| show ip interface interface \| include Proxy\|broadcast | Router | Proxy ARP and directed broadcast settings |
| show ip route [address] | Router | The routing table, or the route for one destination |
| show ip cef address | Router | The CEF FIB entry for a destination |
| show adjacency interface detail | Router | Ready-made Layer 2 headers for next hops |
| show cdp neighbors [detail] / show cdp | IOS | Directly connected Cisco devices; CDP timers |
| show spanning-tree | Switch | Root bridge, port roles and states |
| show logging \| include text | IOS | Log messages with timestamps |
| show running-config \| include text | IOS | Selected lines of the current configuration |
| show clock | IOS | The device time |
| show ip | VPCS | Host address, gateway and MAC address |

## A.3 Testing and troubleshooting

| Command | Device | Purpose |
|---|---|---|
| ping address [repeat n] | IOS | Test reachability with ICMP echo |
| ping address -c n | VPCS | Test reachability, n packets |
| traceroute address [probe n timeout s ttl min max] | IOS | Discover the path with UDP probes |
| trace address | VPCS | Discover the path with ICMP probes |
| clear mac address-table dynamic | Switch | Remove learned MAC addresses |
| clear arp-cache / clear arp | Router / VPCS | Remove ARP entries |
| clear counters interface | IOS | Reset interface counters to start a baseline |
| debug arp / debug ip icmp | Router | Display ARP / ICMP events live |
| undebug all | IOS | Turn off all debugging |
| Ctrl+Shift+6 | IOS | Escape sequence: stop a running ping or traceroute |

## A.4 Wireshark display filters

| Filter | Shows |
|---|---|
| arp | ARP requests, replies, gratuitous ARPs and probes |
| icmp | Ping and ICMP error messages |
| arp \|\| icmp | Both, hiding background traffic |
| udp \|\| icmp | Traceroute probes and their replies |
| stp / cdp / loop | Spanning Tree, CDP and Ethernet keepalive frames |
| ipv6 | All IPv6 traffic |

---

[← Review Questions and Answers](13-review-questions.md) · [Contents](../README.md#contents) · [Final Device Configurations →](appendix-b-device-configurations.md)
