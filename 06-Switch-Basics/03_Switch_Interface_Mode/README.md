# Access and Trunk Port Configuration Lab

## Project Overview

This project demonstrates the configuration of Access Ports and Trunk Ports in a Cisco network using Cisco Packet Tracer.

The main objective of this lab is to understand the difference between Access and Trunk port modes and how switch interfaces are configured to connect different network devices.

The topology consists of one router, one switch, two PCs, one laptop, and one DHCP server.

## Network Topology

The network consists of:

- 1 Cisco Router (Router0)
- 1 Cisco Switch (Switch0)
- 2 PCs (PC0 and PC1)
- 1 Laptop (Laptop0)
- 1 DHCP Server

## IP Addressing Scheme

| Device | IP Address |
|---|---|
| Router0 | 10.10.10.1 |
| DHCP Server | 10.10.10.2 |
| Network Address | 10.10.10.0/28 |
| Subnet Mask | 255.255.255.240 |

End devices receive their IP addresses dynamically from the DHCP server.

## Port Configuration

### 1. Trunk Port Configuration

The connection between Router0 and Switch0 is configured as a Trunk link.

- Router0 Fa0/0 connects to Switch0 Gi0/1.
- Switch0 Gi0/1 is configured as a Trunk port.
- The trunk link carries VLAN-tagged traffic between the switch and router.

### 2. Access Port Configuration

The following switch interfaces are connected to end devices and configured as Access ports.

| Switch Interface | Connected Device | Port Mode |
|---|---|---|
| Fa0/1 | PC0 | Access |
| Fa0/2 | PC1 | Access |
| Fa0/3 | Laptop0 | Access |
| Fa0/4 | DHCP Server | Access |
| Gi0/1 | Router0 | Trunk |

## DHCP Configuration

A DHCP server is connected to Switch0 through an Access port.

- DHCP Server IP: 10.10.10.2
- Network: 10.10.10.0/28
- Default Gateway: 10.10.10.1
- IP addresses are dynamically distributed to connected end devices.

## Technologies and Concepts Practiced

- Access Port Configuration
- Trunk Port Configuration
- Switchport Modes
- Router-to-Switch Connectivity
- DHCP Server Configuration
- Dynamic IP Address Assignment
- Basic Network Connectivity

## Verification Commands

The following commands can be used to verify the switchport configurations.

**Access Port Verification**
```bash
show interfaces switchport
```

**Trunk Port Verification**
```bash
show interfaces trunk
```

**VLAN Verification**
```bash
show vlan brief
```

**Interface Status Verification**
```bash
show ip interface brief
```

## Testing and Verification

- Verified the switchport configurations.
- Checked the trunk and access port assignments.
- Configured dynamic IP address distribution through the DHCP server.
- Tested network connectivity between connected devices.

## Software Used

- Cisco Packet Tracer 9.0.1

## Learning Outcomes

Through this lab, I gained practical experience in configuring Access and Trunk ports on Cisco switches. I also developed a better understanding of switchport modes, router-to-switch connectivity, and DHCP-based IP address assignment.
