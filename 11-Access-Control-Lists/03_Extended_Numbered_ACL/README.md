# Extended Numbered ACL Configuration

## 📌 Project Overview

This lab demonstrates the configuration and implementation of an Extended Numbered Access Control List (ACL) using Cisco Packet Tracer.

The main objective is to control communication between two different networks by filtering traffic based on source IP address, destination IP address, and protocol type.

In this lab, specific HTTP and ICMP traffic is denied, while other permitted traffic is allowed between the Account and Sales departments.

## 🛠️ Tools & Technologies

- Cisco Packet Tracer 9.0.1
- Cisco Routers
- Cisco Layer 2 Switches
- End Devices (PCs)
- Extended Numbered ACL
- EIGRP Routing Protocol

## 🌐 Network Topology

The network consists of two departments connected through two routers.

Department 1: Account

- Network: "172.20.1.0/29"
- Router Gateway: "172.20.1.1"
- Account Server 1: "172.20.1.2"
- Account Server 2: "172.20.1.3"
- PC0: "172.20.1.4"
- PC1: "172.20.1.5"

Department 2: Sales

- Network: "192.168.1.0/29"
- Router Gateway: "192.168.1.1"
- PC2: "192.168.1.2"
- PC3: "192.168.1.3"
- PC4: "192.168.1.4"
- PC5: "192.168.1.5"

Router-to-Router Connection

- Network: "150.150.0.0/30"
- Router 1: "150.150.0.1"
- Router 2: "150.150.0.2"

## ⚙️ Configuration Details

## 1. Routing Configuration

- Configured IP addresses on router interfaces.
- Enabled interfaces using the "no shutdown" command.
- Configured EIGRP with Autonomous System Number 7.
- Established routing between both department networks.

## 2. Extended Numbered ACL Configuration

Configured Extended ACL 150 on Router 1 with the following access-control policies:

|Source IP| Destination IP| Protocol| Action|
|----|----|----|----|
|192.168.1.2| 172.20.1.2| HTTP| Deny|
|192.168.1.3| 172.20.1.3| ICMP| Deny|
|192.168.1.0/24| 172.20.1.0/24| TCP| Permit|
|192.168.1.0/24| 172.20.1.0/24| ICMP| Permit|
|192.168.1.0/24| 172.20.1.0/24| IP| Permit|

## 3. ACL Application

- Applied Extended ACL 150 to Router 1's FastEthernet0/0 interface.
- Applied the ACL in the outbound direction.
- Used specific deny statements followed by permit statements to control traffic.

## 🧪 Testing & Verification

The following tests were performed to verify the ACL configuration:

- Accessing Account Server 1 through HTTP from "192.168.1.2" was denied.
- ICMP communication from "192.168.1.3" to "172.20.1.3" was denied.
- ICMP communication from "192.168.1.4" to Account Server 1 and Account Server 2 was successful.
- HTTP access from "192.168.1.5" to Account Server 1 was successful.

## Verification Commands
```bash
show ip interface brief
show ip route
show access-lists
show ip protocols
```
## 🎯 Learning Outcomes

Through this lab, I practised:

- Configuring Extended Numbered ACLs.
- Understanding source and destination IP filtering.
- Filtering traffic based on TCP and ICMP protocols.
- Controlling HTTP traffic using TCP port 80.
- Applying ACLs to router interfaces.
- Understanding inbound and outbound ACL directions.
- Configuring EIGRP routing between networks.
- Testing and verifying ACL behaviour.

## 📂 Project Files

- "Extended_Numbered_ACL.pkt" – Cisco Packet Tracer project file.
- "commands.txt" – Router configuration commands used in this lab.
- "README.md" – Project documentation.

---
Author: Pranav Mahangare
Project Status: Successfully Configured and Tested
