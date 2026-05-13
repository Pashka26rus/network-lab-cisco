# Cisco Network Lab

## Description

Practical Cisco Packet Tracer lab for enterprise networking: VLANs, routing, NAT, OSPF, eBGP, STP, LACP EtherChannel and troubleshooting.

This lab is used for hands-on practice with VLANs, trunking, inter-VLAN routing, DHCP, NAT/PAT, OSPF, eBGP, STP, LACP EtherChannel and network troubleshooting.

## Features

- VLAN segmentation
- Access and trunk ports
- 802.1Q trunking
- Router-on-a-stick
- Inter-VLAN routing
- DHCP configuration
- ACL basics
- NAT / PAT
- Port forwarding
- OSPF dynamic routing
- eBGP between autonomous systems
- BGP next-hop and AS-path
- BGP summary route
- Default route advertisement via BGP
- STP loop prevention
- Root bridge configuration
- LACP EtherChannel
- Port-channel trunking
- Network troubleshooting

---

## Topology

The lab is based on a multi-router and multi-switch topology.

### Routers

- R1 — AS 65001
- R2 — AS 65002
- R3 — AS 65003

### Router Links

- R1 ↔ R2: `100.0.0.0/24`
- R2 ↔ R3: `200.0.0.0/24`

### Switching

- Branch switches connected with trunk links
- LACP EtherChannel between switches
- Multiple VLANs for client networks
- Router-on-a-stick for inter-VLAN routing

---

## Network Overview

### R1 Site

| VLAN | Network | Gateway |
|---|---|---|
| VLAN 10 | `192.168.10.0/24` | `192.168.10.1` |
| VLAN 20 | `192.168.20.0/24` | `192.168.20.1` |

### R3 Branch Site

| VLAN | Network |
|---|---|
| VLAN 30 | `192.168.30.0/24` |
| VLAN 32 | `192.168.32.0/24` |
| VLAN 33 | `192.168.33.0/24` |
| VLAN 34 | `192.168.34.0/24` |
| VLAN 35 | `192.168.35.0/24` |
| VLAN 36 | `192.168.36.0/24` |

---

## Routing

The lab includes both internal and external routing practice.

### OSPF

OSPF is used for internal dynamic routing practice.

### eBGP

eBGP is configured between different autonomous systems:

- R1 ↔ R2
- R2 ↔ R3

R2 works as a transit AS between R1 and R3.

### BGP Summary Route

R3 advertises a summarized branch route:

```cisco
ip route 192.168.32.0 255.255.248.0 Null0

router bgp 65003
 network 192.168.32.0 mask 255.255.248.0
```

Expected route on R2:

```text
192.168.32.0/21 via 200.0.0.2 AS 65003
```

---

## Switching

The switching part of the lab includes VLANs, trunking, STP and EtherChannel.

### STP

STP is used to prevent Layer 2 loops between switches.

One switch is manually configured as the root bridge using STP priority.

Example:

```cisco
spanning-tree vlan 30,32,33,34,35,36 priority 4096
```

### LACP EtherChannel

Two physical links are combined into one logical Port-channel.

Example:

```text
Fa0/23 + Fa0/24 = Port-channel 1
```

LACP configuration example:

```cisco
interface range fa0/23 - 24
 switchport mode trunk
 switchport trunk allowed vlan 30,32,33,34,35,36
 channel-group 1 mode active

interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 30,32,33,34,35,36
```

Expected verification result:

```text
Po1(SU)   LACP   Fa0/23(P) Fa0/24(P)
```

---

## Configuration Notes

The lab includes practical configuration examples for:

- VLAN creation and port assignment
- Access port configuration
- Trunk port configuration
- Router-on-a-stick subinterfaces
- DHCP pools for different VLANs
- NAT / PAT configuration
- Port forwarding
- ACL basics
- OSPF neighbor configuration
- eBGP neighbor configuration
- BGP network advertisement
- BGP summary route with Null0
- STP root bridge priority
- LACP EtherChannel configuration
- Port-channel trunk configuration

---

## Troubleshooting Notes

The lab also includes troubleshooting practice for common network issues:

- Checking IP addressing and default gateways
- Verifying VLAN membership
- Troubleshooting access and trunk ports
- Checking allowed VLANs on trunks
- Verifying inter-VLAN routing
- Checking DHCP address assignment
- Troubleshooting NAT / PAT
- Verifying OSPF neighbors
- Checking learned OSPF routes
- Checking BGP neighbor state
- Troubleshooting missing BGP routes
- Checking BGP next-hop issues
- Verifying STP root bridge
- Checking blocked STP ports
- Troubleshooting EtherChannel and LACP status
- Testing link failure inside EtherChannel

---

## Useful Commands

### VLAN and Trunk

- `show vlan brief`
- `show interfaces trunk`
- `show interfaces status`

### Interfaces

- `show ip interface brief`
- `show running-config`
- `show running-config interface fa0/1`
- `show running-config interface port-channel 1`

### Routing

- `show ip route`
- `show ip route ospf`
- `show ip route bgp`

### OSPF

- `show ip ospf neighbor`
- `show ip route ospf`

### BGP

- `show ip bgp`
- `show ip bgp summary`
- `show ip route bgp`

### STP

- `show spanning-tree`
- `show spanning-tree vlan 30`

### EtherChannel

- `show etherchannel summary`
- `show interfaces trunk`
- `show running-config interface port-channel 1`

---

## What I Learned

During this lab, I practiced:

- How VLANs separate network traffic
- How access and trunk ports work
- How 802.1Q tagging works
- How router-on-a-stick provides inter-VLAN routing
- How DHCP assigns IP addresses to clients
- How NAT/PAT provides internet access simulation
- How port forwarding works
- How ACLs can filter traffic
- How OSPF exchanges routes
- How eBGP connects different autonomous systems
- How BGP next-hop and AS-path work
- How to advertise networks in BGP
- How to advertise summary routes in BGP
- How STP prevents Layer 2 loops
- How root bridge election works
- How LACP EtherChannel provides redundancy
- How to troubleshoot routing, switching, trunking and BGP issues

---

## Files

- `.pkt` file — Cisco Packet Tracer topology
- Configuration notes — saved examples of router and switch configuration
- Troubleshooting notes — useful commands and checks for finding network problems

---

## Status

Work in progress.

This lab is continuously updated while I practice new networking topics.
