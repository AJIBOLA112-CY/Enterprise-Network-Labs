# Lab 2: Multi-Site Enterprise Network

## Project Overview

This lab builds a multi-site enterprise network in Cisco Packet Tracer, connecting a Head Office (HQ) and a Branch Office over two WAN links.

The implementation focuses on Layer 2 redundancy, VLAN segmentation, inter-VLAN routing, DHCP, and dynamic routing with OSPF. Security hardening and WAN failover validation are tracked separately below so that only completed tests are reported as verified.

## Topology

![Lab 2 Multi-Site Enterprise Network Topology](Screenshot%20(1044).png)

*Figure 1: Packet Tracer logical topology showing the HQ and Branch sites, dual WAN links, HQ EtherChannel links, access switches, and end-user PCs.*

### Head Office
- HQ-Router (Cisco 2911)
- HQ-SW1 and HQ-SW2 (Cisco 2960)
- Four end-user PCs
- Two physical links between HQ-SW1 and HQ-SW2, bundled using LACP EtherChannel
- Router-on-a-Stick connection from HQ-Router to HQ-SW1

### Branch Office
- Branch-Router (Cisco 2911)
- BR-SW1 (Cisco 2960)
- Two end-user PCs
- Router-on-a-Stick connection from Branch-Router to BR-SW1

### WAN
- Primary WAN: HQ 10.0.0.1/30 to Branch 10.0.0.2/30
- Backup WAN: HQ 10.0.0.5/30 to Branch 10.0.0.6/30

## IP Addressing Plan

| Site / Department | VLAN | Network | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| HQ Operations | 10 | 172.16.10.0/25 | 255.255.255.128 | 172.16.10.1 |
| HQ Finance | 20 | 172.16.10.128/26 | 255.255.255.192 | 172.16.10.129 |
| Branch Staff | 30 | 172.16.20.0/25 | 255.255.255.128 | 172.16.20.1 |

### WAN Addressing

| Link | HQ Interface / Address | Branch Interface / Address | Subnet |
|---|---|---|---|
| Primary | G0/0 — 10.0.0.1/30 | G0/0 — 10.0.0.2/30 | 10.0.0.0/30 |
| Backup | G0/1 — 10.0.0.5/30 | G0/1 — 10.0.0.6/30 | 10.0.0.4/30 |

## VLANs and Access Port Assignments

### HQ
| Switch | Port | Endpoint | VLAN |
|---|---|---|---:|
| HQ-SW1 | Fa0/1 | PC0 — Operations | 10 |
| HQ-SW1 | Fa0/2 | PC1 — Finance | 20 |
| HQ-SW2 | Fa0/1 | PC2 — Operations | 10 |
| HQ-SW2 | Fa0/2 | PC3 — Finance | 20 |

### Branch
| Switch | Port | Endpoint | VLAN |
|---|---|---|---:|
| BR-SW1 | Fa0/1 | PC4 — Branch Staff | 30 |
| BR-SW1 | Fa0/2 | PC5 — Branch Staff | 30 |

## Layer 2 Redundancy: LACP EtherChannel

Two physical links connect HQ-SW1 and HQ-SW2:
- Fa0/23 to Fa0/23
- Fa0/24 to Fa0/24

Both switches use LACP active mode to form Port-channel 1.

```cisco
interface range fa0/23 - 24
 channel-group 1 mode active

interface port-channel 1
 switchport mode trunk
```

**Verification:** `show etherchannel summary` showed Port-channel 1 as Layer 2 and in use, with both physical interfaces bundled. During a resilience check, one physical member link was disconnected; the port-channel remained operational and a ping between PCs on different HQ switches continued to succeed.

## Spanning Tree Protocol

HQ-SW1 was configured as the primary root bridge for VLANs 10 and 20. HQ-SW2 was configured as the secondary root bridge.

```cisco
! HQ-SW1
spanning-tree vlan 10,20 root primary

! HQ-SW2
spanning-tree vlan 10,20 root secondary
```

**Verification:** Spanning-tree output identified HQ-SW1 as the root bridge. HQ-SW2 showed the expected higher bridge priority, and Port-channel 1 was forwarding.

## Inter-VLAN Routing

Router-on-a-Stick provides the default gateways for the HQ and Branch VLANs.

### HQ-Router

```cisco
interface gigabitEthernet0/2
 no shutdown

interface gigabitEthernet0/2.10
 encapsulation dot1Q 10
 ip address 172.16.10.1 255.255.255.128

interface gigabitEthernet0/2.20
 encapsulation dot1Q 20
 ip address 172.16.10.129 255.255.255.192
```

### Branch-Router

```cisco
interface gigabitEthernet0/2
 no shutdown

interface gigabitEthernet0/2.30
 encapsulation dot1Q 30
 ip address 172.16.20.1 255.255.255.128
```

The switch uplinks to the routers were configured as 802.1Q trunks. The HQ uplink is HQ-SW1 G0/1; the Branch uplink is BR-SW1 G0/1.

## DHCP

Each site router provides DHCP for its local VLANs.

### HQ DHCP

```cisco
ip dhcp excluded-address 172.16.10.1 172.16.10.10
ip dhcp pool HQ-OPERATIONS
 network 172.16.10.0 255.255.255.128
 default-router 172.16.10.1
 dns-server 8.8.8.8

ip dhcp excluded-address 172.16.10.129 172.16.10.138
ip dhcp pool HQ-FINANCE
 network 172.16.10.128 255.255.255.192
 default-router 172.16.10.129
 dns-server 8.8.8.8
```

### Branch DHCP

```cisco
ip dhcp excluded-address 172.16.20.1 172.16.20.10
ip dhcp pool BRANCH-STAFF
 network 172.16.20.0 255.255.255.128
 default-router 172.16.20.1
 dns-server 8.8.8.8
```

**Verification:** Branch PCs received DHCP addresses 172.16.20.11 and 172.16.20.12, and PC4 successfully pinged its default gateway. HQ Operations and Finance PCs also received leases from their respective pools. HQ PC0 successfully pinged PC1 across VLANs.

## Dynamic Routing: OSPF

OSPF process 1 was configured in Area 0. The planned router IDs are:
- HQ-Router: 1.1.1.1
- Branch-Router: 2.2.2.2

### HQ-Router

```cisco
router ospf 1
 router-id 1.1.1.1
 passive-interface GigabitEthernet0/2.10
 passive-interface GigabitEthernet0/2.20
 network 172.16.10.0 0.0.0.127 area 0
 network 172.16.10.128 0.0.0.63 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
```

The HQ Operations subinterface also had OSPF enabled directly with:

```cisco
interface GigabitEthernet0/2.10
 ip ospf 1 area 0
```

### Branch-Router

```cisco
router ospf 1
 router-id 2.2.2.2
 network 172.16.20.0 0.0.0.127 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
 passive-interface GigabitEthernet0/2.30
```

**Verification completed so far:**
- The Branch router displayed two FULL OSPF adjacencies to HQ-Router, one over each WAN link.
- The HQ routing table learned the Branch LAN route 172.16.20.0.
- The Branch routing table learned both HQ LAN routes, 172.16.10.0 and 172.16.10.128.
- The displayed learned routes used the primary WAN next hop.

**Still to validate:** Configure and verify preferred primary/backup OSPF path costs, then deliberately disable the primary WAN and confirm traffic reroutes over the backup link. Do not treat the existence of two OSPF neighbours as proof that failover has been tested.

## Verification Commands

| Command | Purpose |
|---|---|
| `show etherchannel summary` | Check EtherChannel membership and state |
| `show interfaces trunk` | Verify trunk links |
| `show spanning-tree vlan 10` | Check STP root and port roles |
| `show vlan brief` | Verify VLANs and access port assignments |
| `show ip interface brief` | Check interface status and addressing |
| `show ip dhcp binding` | Inspect DHCP leases |
| `show ip ospf neighbor` | Check OSPF adjacencies |
| `show ip ospf interface brief` | Check OSPF-enabled interfaces |
| `show ip route` | Inspect learned and connected routes |
| `ping` | Test reachability |

## Remaining Implementation and Tests

The following requirements are not yet documented as completed:
- Configure and test SSH version 2 access on HQ-Router.
- Configure Branch switch access-port security with sticky MAC learning and a maximum of one MAC address per port; test the selected violation action.
- Set OSPF primary/backup path preference and perform a controlled primary-WAN failure test.
- Capture final screenshots and verify the saved Packet Tracer file after the remaining changes.

## Skills Practised

- Multi-site network design
- IPv4 subnetting and addressing
- VLAN segmentation and 802.1Q trunking
- LACP EtherChannel
- Spanning Tree Protocol root bridge selection
- Router-on-a-Stick inter-VLAN routing
- DHCP configuration and troubleshooting
- OSPF configuration and route verification
- Network resilience testing

## Project File

The Packet Tracer simulation is stored at:

`Packet-Tracer/Enterprise-Network-Labs-two.pkt`

## Learning Notes

This lab demonstrates that different redundancy mechanisms solve different problems:
- EtherChannel combines multiple physical switch links into one logical link and can maintain connectivity when one member link fails.
- STP prevents Layer 2 loops and controls which redundant paths forward.
- OSPF exchanges routes between routers and can provide alternate Layer 3 paths when routing metrics and failure behaviour are configured and tested.
