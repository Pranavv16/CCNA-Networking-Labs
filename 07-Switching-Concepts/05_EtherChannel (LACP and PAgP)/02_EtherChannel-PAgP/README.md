# EtherChannel Using PAgP

## 📌 Overview

This lab demonstrates the configuration of EtherChannel using Port Aggregation Protocol (PAgP) in Cisco Packet Tracer.

PAgP is a Cisco proprietary protocol that allows multiple physical Ethernet links to be combined into a single logical link. It provides increased bandwidth and link redundancy between switches.

## 🎯 Objectives

- Understand EtherChannel technology.
- Understand PAgP negotiation.
- Configure EtherChannel using Desirable and Auto modes.
- Create a logical Port-channel interface.
- Configure trunking over EtherChannel.
- Understand link aggregation and redundancy.
- Verify EtherChannel operation.
- Test connectivity during physical link failure.

## 🖥️ Network Topology

The lab consists of two Cisco 2960 switches connected through two physical Ethernet links. These links are bundled into one logical Port-channel using PAgP.

Devices Used

- 2 × Cisco 2960 Layer 2 Switches
- 4 × PCs
- Ethernet cables

## 🌐 IP Addressing Table

|Device| VLAN| IP Address| Subnet Mask|
|----|----|----|----|
|PC1| 10| 192.168.10.1| 255.255.255.0|
|PC2| 20| 192.168.20.1| 255.255.255.0|
|PC3| 10| 192.168.10.2| 255.255.255.0|
|PC4| 20| 192.168.20.2| 255.255.255.0|

## ⚙️ Configuration

1. Create VLANs

Create VLAN 10 (SALES) and VLAN 20 (HR) on both switches.

2. Configure PAgP EtherChannel

Configure two physical interfaces as members of Port-channel 1.

- SW1: Desirable Mode
- SW2: Auto Mode

PAgP supports Desirable-Desirable and Desirable-Auto combinations.

3. Configure Trunking

Configure Port-channel 1 as a trunk to carry VLAN 10 and VLAN 20 traffic between switches.

## Verification Commands
```bash
show etherchannel summary
show etherchannel port-channel
show pagp neighbor
show interfaces port-channel 1
show interfaces trunk
show vlan brief
```

## 🔍 Lab Testing

- Verified PAgP EtherChannel formation.
- Verified Port-channel 1 status.
- Identified bundled physical interfaces.
- Verified trunk configuration.
- Tested communication between PCs in the same VLAN.
- Disconnected one physical link to verify redundancy.
- Verified connectivity through the remaining active link.

## 📚 Key Learnings

- EtherChannel combines multiple physical links into one logical link.
- PAgP is a Cisco proprietary negotiation protocol.
- Desirable and Auto are PAgP negotiation modes.
- Desirable-Desirable and Desirable-Auto combinations can form EtherChannel.
- Auto-Auto does not establish a PAgP EtherChannel.
- EtherChannel provides link redundancy and load distribution.

## 🛠️ Tools & Technologies

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switches
- EtherChannel
- PAgP (Cisco Proprietary)
- VLAN
- Trunking

## 📂 Project Files

- `01_Packet_Tracer_Lab.pkt` – Cisco Packet Tracer project file.
- `02_Commands.txt` – Configuration and verification commands.
- `Screenshots/` – Network topology and verification screenshots.

---

Author: Pranav Mahangare
Domain: Networking | CCNA Practical Labs
