# EtherChannel Using LACP.

## 📌 Overview

This lab demonstrates the configuration of EtherChannel using Link Aggregation Control Protocol (LACP) in Cisco Packet Tracer.

LACP is an industry-standard protocol defined by IEEE that allows multiple physical Ethernet links to be combined into a single logical link. It provides increased bandwidth and link redundancy between switches.

## 🎯 Objectives

- Understand EtherChannel technology.
- Understand LACP negotiation.
- Configure EtherChannel using Active and Passive modes.
- Create a logical Port-channel interface.
- Configure trunking over EtherChannel.
- Understand link aggregation and redundancy.
- Verify EtherChannel operation.
- Test connectivity during physical link failure.

## 🖥️ Network Topology

The lab consists of two Cisco 2960 switches connected through two physical Ethernet links. These links are bundled into one logical Port-channel using LACP.

## Devices Used

- 2 × Cisco 2960 Layer 2 Switches
- 4 × PCs
- Ethernet cables

## 🌐 IP Addressing Table

| Device | VLAN |  IP Address  | Subnet Mask   |
| ------ | ---- | ------------ | ------------- |
|   PC1  |  10  | 192.168.10.1 | 255.255.255.0 |
|   PC2  |  20  | 192.168.20.1 | 255.255.255.0 |
|   PC3  |  10  | 192.168.10.2 | 255.255.255.0 |
|   PC4  |  20  | 192.168.20.2 | 255.255.255.0 |

⚙️ Configuration

1. Create VLANs

Create VLAN 10 (SALES) and VLAN 20 (HR) on both switches.

2. Configure LACP EtherChannel

Configure two physical interfaces as members of Port-channel 1.

- SW1: Active Mode
- SW2: Passive Mode

LACP supports Active-Active and Active-Passive negotiation.

3. Configure Trunking

Configure Port-channel 1 as a trunk to carry VLAN 10 and VLAN 20 traffic between switches.

## Verification Commands
```bash
show etherchannel summary
show etherchannel port-channel
show lacp neighbor
show interfaces port-channel 1
show interfaces trunk
show vlan brief
```

## 🔍 Lab Testing

- Verified LACP EtherChannel formation.
- Verified Port-channel 1 status.
- Identified bundled physical interfaces.
- Verified trunk configuration.
- Tested communication between PCs in the same VLAN.
- Disconnected one physical link to verify redundancy.
- Verified connectivity through the remaining active link.

## 📚 Key Learnings

- EtherChannel combines multiple physical links into one logical link.
- LACP is an IEEE-standard link aggregation protocol.
- Active and Passive are LACP negotiation modes.
- Active-Active and Active-Passive combinations can form EtherChannel.
- Passive-Passive does not establish an LACP EtherChannel.
- EtherChannel provides link redundancy and load distribution.

## 🛠️ Tools & Technologies

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switches
- EtherChannel
- LACP (IEEE 802.3ad / 802.1AX)
- VLAN
- Trunking

## 📂 Project Files

- `01_Packet_Tracer_Lab.pkt` – Cisco Packet Tracer project file.
- `Commands.txt` – Configuration and verification commands.
- `Screenshots/` – Network topology and verification screenshots.

---

Author: Pranav Mahangare
Domain: Networking | CCNA Practical Labs
