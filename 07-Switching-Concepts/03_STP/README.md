# Spanning Tree Protocol (STP) Lab

## 📌 Overview

This lab demonstrates the implementation of Spanning Tree Protocol (STP) in a redundant Layer 2 switched network using Cisco Packet Tracer.

STP is used to prevent Layer 2 switching loops by logically blocking redundant paths while maintaining network redundancy and availability.

## 🎯 Objectives

- Understand the working of Spanning Tree Protocol.
- Understand Root Bridge election.
- Identify Root Ports and Designated Ports.
- Identify Alternate/Blocking Ports.
- Configure STP priority to control Root Bridge election.
- Observe STP convergence after a link failure.
- Verify network connectivity.

## 🖥️ Network Topology

The lab consists of three Cisco 2960 switches connected in a triangle topology, creating redundant paths between switches.

Devices Used

- 3 × Cisco 2960 Layer 2 Switches
- 3 × PCs
- Ethernet cables

## 🌐 IP Addressing Table

| Device | IP Address  | Subnet Mask   |
| ------ | ----------- | ------------- |
|  PC1   | 192.168.1.1 | 255.255.255.0 |
|  PC2   | 192.168.1.2 | 255.255.255.0 |

## Configure Root Bridge Priority

On SW1:

configure terminal
spanning-tree vlan 1 priority 4096

This configuration gives SW1 a lower bridge priority, making it the Root Bridge, assuming no other switch has a lower Bridge ID.

## Verification Commands
```bash
show spanning-tree vlan 1
show spanning-tree summary 
show spanning-tree interface
```
## 🔍 Lab Testing

- Verified Root Bridge election.
- Identified Root Ports and Designated Ports.
- Observed the Alternate/Blocking Port.
- Tested connectivity between all PCs using ping.
- Disconnected a redundant link to observe STP reconvergence.
- Verified network connectivity after link failure.

## 📚 Key Learnings

- STP prevents Layer 2 switching loops.
- Root Bridge election is based on the lowest Bridge ID.
- STP maintains a loop-free logical topology.
- Redundant links provide network availability.
- STP can restore connectivity when an active link fails.

## 🛠️ Tools & Technologies

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switches
- Spanning Tree Protocol (STP)
- Layer 2 Switching

## 📂 Project Files

- `STP-Lab.pkt` – Cisco Packet Tracer project file.
- `Commands.txt` - Configuration commands used in this lab.
- `Screenshots/` – Lab topology and verification screenshots.

---
