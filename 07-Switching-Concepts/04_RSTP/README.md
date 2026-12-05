# Rapid Spanning Tree Protocol (RSTP) Lab

## 📌 Overview

This lab demonstrates the implementation of Rapid Spanning Tree Protocol (RSTP) in a redundant Layer 2 switched network using Cisco Packet Tracer.

RSTP is an enhanced version of STP that provides faster convergence after network topology changes while preventing Layer 2 switching loops.

## 🎯 Objectives

- Understand the working of Rapid Spanning Tree Protocol.
- Understand the differences between STP and RSTP.
- Configure Rapid PVST+ on Cisco switches.
- Understand Root Bridge election.
- Identify Root Ports, Designated Ports, and Alternate Ports.
- Understand RSTP port states.
- Observe rapid convergence after link failure.
- Verify network connectivity.

## 🖥️ Network Topology

The lab consists of three Cisco 2960 switches connected in a triangle topology, creating redundant paths between switches.

### Devices Used

- 3 × Cisco 2960 Layer 2 Switches
- 3 × PCs
- Ethernet cables

## 🌐 IP Addressing Table

| Device | IP Address  |  Subnet Mask  |
| ------ | ----------- | ------------- |
|  PC1   | 192.168.1.1 | 255.255.255.0 |
|  PC2   | 192.168.1.2 | 255.255.255.0 |

## ⚙️ Configuration

### 1. Enable Rapid PVST+

Execute on all three switches:

configure terminal
spanning-tree mode rapid-pvst

### 2. Configure Root Bridge

On SW1:

spanning-tree vlan 1 priority 4096

This sets SW1 as the Root Bridge, assuming the other switches have higher Bridge IDs.

### 3. Verification Commands
```bash 
show spanning-tree
show spanning-tree vlan 1
show spanning-tree root
show spanning-tree blockedports
show spanning-tree summary
```

## 🔍 Lab Testing

- Verified Rapid PVST+ configuration.
- Verified Root Bridge election.
- Identified Root, Designated, and Alternate Ports.
- Observed RSTP port states.
- Tested network connectivity using ping.
- Disconnected an active link to observe rapid reconvergence.
- Verified connectivity after link failure.

## 📚 Key Learnings

- RSTP prevents Layer 2 switching loops.
- RSTP provides faster convergence than traditional STP.
- RSTP uses Root, Designated, Alternate, and Backup port roles.
- RSTP uses Discarding, Learning, and Forwarding port states.
- Rapid PVST+ provides a separate spanning-tree instance per VLAN.

## 🛠️ Tools & Technologies

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switches
- Rapid Spanning Tree Protocol (RSTP)
- Rapid PVST+
- Layer 2 Switching

## 📂 Project Files

- `RSTP-Lab.pkt` – Cisco Packet Tracer project file.
- `Commands.txt` - Configuration commands used in this lab.
- `Screenshots/` – Network topology and verification screenshots.

---
Domain: Networking | CCNA Practical Labs
