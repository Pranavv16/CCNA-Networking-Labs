# VLAN Trunking Protocol (VTP) Configuration Lab

## Project Overview

This project demonstrates the configuration and implementation of VLAN Trunking Protocol (VTP) in a multi-switch network using Cisco Packet Tracer.

The main objective of this lab is to understand how VTP manages and distributes VLAN information between switches within a network. I configured different VTP modes, including Server, Client, and Transparent, to understand their roles in VLAN management.

The network consists of five switches, one router, and multiple end devices distributed across three VLANs.

## Network Topology

The topology consists of:

- 5 Cisco Switches
- 1 Router
- 11 End Devices (Laptops)
- 3 VLANs (VLAN 10, VLAN 20, VLAN 30)

## VTP Configuration

The switches are configured in the following VTP modes:

| Switch | VTP Mode | Role |
|---|---|---|
| Switch1 | Server | VTP Server |
| Switch2 | Client | VTP Client |
| Switch3 | Client | VTP Client |
| Switch4 | Client | VTP Client |
| Switch5 | Transparent | VTP Transparent |

### VTP Server (Switch1)
- Configured as the VTP Server.
- Responsible for creating, modifying, and deleting VLANs.
- Distributes VLAN information to other switches through trunk connections.

### VTP Clients (Switch2, Switch3, Switch4)
- Configured as VTP Clients.
- Receive VLAN information from the VTP Server.
- Use the VLAN information distributed through VTP.

### VTP Transparent (Switch5)
- Configured in VTP Transparent mode.
- Maintains its VLAN configuration independently.
- Does not synchronize its local VLAN database with the VTP Server.

## VLAN Configuration

Three VLANs are used throughout the network.

| VLAN ID | VLAN Name |
|---|---|
| 10 | VLAN 10 |
| 20 | VLAN 20 |
| 30 | VLAN 30 |

### End Device Distribution

| Switch | VLAN 10 | VLAN 20 | VLAN 30 |
|---|---|---|---|
| Switch1 | Laptop1 | Laptop2 | Laptop3 |
| Switch2 | Laptop4 | Laptop5 | - |
| Switch3 | Laptop6 | Laptop7 | Laptop8 |
| Switch4 | Laptop9 | Laptop10 | Laptop11 |
| Switch5 | - | - | - |

## Network Connectivity

- Switch1 is connected to Switch2.
- Switch2 is connected to Switch3.
- Switch3 is connected to Switch4.
- Switch4 is connected to Switch5.
- Inter-switch connections are designed to carry VLAN traffic.
- A router is connected to Switch1.

## Technologies and Concepts Practiced

- VLAN Configuration
- VLAN Trunking Protocol (VTP)
- VTP Server Mode
- VTP Client Mode
- VTP Transparent Mode
- VLAN Propagation
- Switch-to-Switch Connectivity
- Trunk Links
- VLAN Segmentation
- Network Connectivity Testing

## Verification Commands

The following commands can be used to verify the VTP and VLAN configuration:

**VTP Verification**
```bash
show vtp status
show vtp counters
```

**VLAN Verification**
```bash
show vlan brief
```

**Trunk Verification**
```bash
show interfaces trunk
```

**Switch Configuration Verification**
```bash
show running-config
```

## Testing and Results

Connectivity testing was performed using ICMP packets between selected end devices.

The Packet Tracer simulation shows successful ICMP transmissions between the tested devices.

The lab helps demonstrate how VLAN information is managed across multiple switches using different VTP modes.

## Software Used

- Cisco Packet Tracer 9.0.1

## Learning Outcome

Through this lab, I gained practical experience with VTP configuration and its different operating modes. I also developed a better understanding of VLAN management, VLAN propagation, trunk connectivity, and switch-to-switch communication in a multi-switch network.
