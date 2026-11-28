# Final Device Configurations

These are the final running configurations, taken from the lab after all troubleshooting tickets were reversed. Consecutive empty ! lines were reduced to one for readability. The configurations contain no passwords.

> **Lab defaults, not production settings**
>
> Some lines come from the PNETLab images, not from this lab: **privilege level 15** and **exec-timeout 0 0** on the console, **no ip icmp rate-limit unreachable**, and **ip http server** on the switches. A production device needs console and VTY passwords or AAA, SSH, a login banner, NTP, syslog, and the HTTP server disabled. These are covered in the device-security lab.
>
> On R1, **line vty 0 4** has **login** with no password and **transport input none**, so remote access is impossible. On the switches, **login** with no password also blocks Telnet and SSH logins.

## B.1 R1 (Cisco IOSv 15.9)

```text

Current configuration : 1388 bytes
!
! Last configuration change at 15:11:20 UTC Sun Nov 22 2026
!
version 15.9
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname R1
!
boot-start-marker
boot-end-marker
!
no aaa new-model
!
mmi polling-interval 60
no mmi auto-configure
no mmi pvc
mmi snmp-timeout 180
!
no ip icmp rate-limit unreachable
!
no ip domain lookup
ip cef
no ipv6 cef
!
multilink bundle-name authenticated
!
redundancy
!
no cdp log mismatch duplex
!
ip tcp synwait-time 5
!
interface GigabitEthernet0/0
 description LAN-A-TO-SW1-Gi0/0
 ip address 192.168.10.1 255.255.255.0
 duplex auto
 speed auto
 media-type rj45
!
interface GigabitEthernet0/1
 description LAN-B-TO-SW2-Gi0/0
 ip address 192.168.20.1 255.255.255.0
 duplex auto
 speed auto
 media-type rj45
!
interface GigabitEthernet0/2
 no ip address
 shutdown
 duplex auto
 speed auto
 media-type rj45
!
interface GigabitEthernet0/3
 no ip address
 shutdown
 duplex auto
 speed auto
 media-type rj45
!
ip forward-protocol nd
!
no ip http server
no ip http secure-server
!
ipv6 ioam timestamp
!
control-plane
!
line con 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line aux 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line vty 0 4
 login
 transport input none
!
no scheduler allocate
!
end
```

## B.2 SW1 (Cisco IOSvL2 15.2)

Gi0/0 includes the DTP hardening from Section 6.6: **switchport mode access** and **switchport nonegotiate**.

```text
Building configuration...

Current configuration : 1407 bytes
!
! Last configuration change at 11:40:08 UTC Sun Nov 22 2026
!
version 15.2
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
service compress-config
!
hostname SW1
!
boot-start-marker
boot-end-marker
!
no aaa new-model
!
no ip routing
no ip icmp rate-limit unreachable
!
no ip domain-lookup
no ip cef
no ipv6 cef
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface GigabitEthernet0/0
 description UPLINK-TO-R1-Gi0/0
 switchport mode access
 switchport nonegotiate
 negotiation auto
!
interface GigabitEthernet0/1
 description PC1
 negotiation auto
!
interface GigabitEthernet0/2
 description PC2
 negotiation auto
!
interface GigabitEthernet0/3
 negotiation auto
!
interface GigabitEthernet1/0
 negotiation auto
!
interface GigabitEthernet1/1
 negotiation auto
!
interface GigabitEthernet1/2
 negotiation auto
!
interface GigabitEthernet1/3
 negotiation auto
!
ip forward-protocol nd
!
ip tcp synwait-time 5
ip http server
ip http secure-server
!
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip ssh client algorithm encryption aes128-ctr aes192-ctr aes256-ctr
!
control-plane
!
line con 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line aux 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line vty 0 4
 login
!
end
```

## B.3 SW2 (Cisco IOSvL2 15.2)

```text
Building configuration...

Current configuration : 1342 bytes
!
! Last configuration change at 15:04:39 UTC Sun Nov 22 2026
!
version 15.2
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
service compress-config
!
hostname SW2
!
boot-start-marker
boot-end-marker
!
no aaa new-model
!
no ip routing
no ip icmp rate-limit unreachable
!
no ip domain-lookup
no ip cef
no ipv6 cef
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface GigabitEthernet0/0
 description UPLINK-TO-R1-Gi0/1
 negotiation auto
!
interface GigabitEthernet0/1
 description PC3
 negotiation auto
!
interface GigabitEthernet0/2
 negotiation auto
!
interface GigabitEthernet0/3
 negotiation auto
!
interface GigabitEthernet1/0
 negotiation auto
!
interface GigabitEthernet1/1
 negotiation auto
!
interface GigabitEthernet1/2
 negotiation auto
!
interface GigabitEthernet1/3
 negotiation auto
!
ip forward-protocol nd
!
ip tcp synwait-time 5
ip http server
ip http secure-server
!
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip ssh client algorithm encryption aes128-ctr aes192-ctr aes256-ctr
!
control-plane
!
line con 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line aux 0
 exec-timeout 0 0
 privilege level 15
 logging synchronous
line vty 0 4
 login
!
end
```

## B.4 Hosts (VPCS)

```text
PC1> show ip
name: PC1
eth0: 192.168.10.11/24 gateway 192.168.10.1 mac 00:50:79:66:00:04 mtu 9000

PC2> show ip
name: PC2
eth0: 192.168.10.12/24 gateway 192.168.10.1 mac 00:50:79:66:00:05 mtu 9000

PC3> show ip
name: PC3
eth0: 192.168.20.11/24 gateway 192.168.20.1 mac 00:50:79:66:00:06 mtu 9000
```

## B.5 Minimum configuration to rebuild the lab

To rebuild the lab quickly from wiped nodes, only these commands are needed:

```text
! R1
hostname R1
interface GigabitEthernet0/0
 description LAN-A-TO-SW1-Gi0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface GigabitEthernet0/1
 description LAN-B-TO-SW2-Gi0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown

! SW1
hostname SW1
no ip routing
interface GigabitEthernet0/0
 description UPLINK-TO-R1-Gi0/0
 switchport mode access
 switchport nonegotiate
interface GigabitEthernet0/1
 description PC1
interface GigabitEthernet0/2
 description PC2

! SW2
hostname SW2
no ip routing
interface GigabitEthernet0/0
 description UPLINK-TO-R1-Gi0/1
interface GigabitEthernet0/1
 description PC3

! Hosts
PC1> ip 192.168.10.11/24 192.168.10.1
PC2> ip 192.168.10.12/24 192.168.10.1
PC3> ip 192.168.20.11/24 192.168.20.1
```

---

[← Command Reference](appendix-a-command-reference.md) · [Contents](../README.md#contents)
