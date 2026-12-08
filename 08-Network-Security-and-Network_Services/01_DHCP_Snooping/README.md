# DHCP Snooping Configuration Lab

## Overview
This lab demonstrates the configuration and verification of **DHCP Snooping** in Cisco Packet Tracer. DHCP Snooping is a Layer 2 security feature used to protect a network against unauthorized DHCP servers and rogue DHCP messages.

## Network Topology
The lab consists of:
- 1 Router
- 1 Layer 2 Switch
- 1 DHCP Server
- 9 PCs

## Technologies & Concepts Practiced
- DHCP Snooping
- Trusted and Untrusted Ports
- VLAN 1 Configuration
- Access Port Configuration
- Trunk Port Configuration
- DHCP Snooping Rate Limiting
- DHCP Snooping Verification

## Configuration Details

### Switch Configuration
- Disabled DNS lookup.
- Configured GigabitEthernet 0/1 as a trunk port.
- Configured FastEthernet 0/1–10 as access ports.
- Enabled DHCP Snooping globally.
- Enabled DHCP Snooping for VLAN 1.
- Configured FastEthernet 0/1 as a trusted port.
- Configured DHCP Snooping rate limiting.
- Verified the configuration using `show ip dhcp snooping`.

### Router Configuration
- Configured FastEthernet 0/0 with IP address `192.168.1.1/24`.
- Enabled the interface.
- Saved the configuration.

## Verification Commands

```bash
show ip dhcp snooping
show running-config
```

## Learning Outcome
Through this lab, I practiced implementing DHCP Snooping on a Layer 2 switch and learned how trusted ports, untrusted ports, and rate limiting help protect a network from rogue DHCP server activities.

## Project Files
- Packet Tracer topology file (`.pkt`)
- Configuration commands (`.txt`)
- Network topology and configuration screenshots

