# Static Named Standard ACL Lab

## 📌 Project Overview

This lab demonstrates the configuration and implementation of a Named Standard Access Control List (ACL) in Cisco Packet Tracer to control network access between different departments.

The network consists of three departments: HR, IT, and Server. The main objective is to restrict HR department devices from accessing the Server Department while allowing all other network communication.

## 🎯 Lab Objectives

- Configure IP addressing on router interfaces.
- Establish communication between three different departmental networks.
- Create a Named Standard ACL using a custom name.
- Deny HR Department access to the Server Department.
- Permit communication between all other departments.
- Apply the ACL to the appropriate router interface in the outbound direction.
- Verify access restrictions using ping commands.

## 🖥️ Network Topology

The lab consists of:

- 1 Cisco Router
- 3 Cisco Switches
- 4 PCs (HR and IT Departments)
- 2 Servers (Server Department)

## IP Addressing Scheme

|Department| Network Address| Default Gateway|
|----|----|----|
|HR Department| 192.168.10.0|255.255.255.0| 192.168.10.1|
|IT Department| 192.168.20.0|255.255.255.0| 192.168.20.1|
|Server Department| 192.168.30.0|255.255.255.0| 192.168.30.1|

## Device IP Addressing

|Device| IP Address|
|----|----|
|PC1 (HR)| 192.168.10.2|
|PC2 (HR)| 192.168.10.3|
|PC3 (IT)| 192.168.20.2|
|PC4 (IT)| 192.168.20.3|
|Server1| 192.168.30.2|
|Server2| 192.168.30.3|

## ⚙️ ACL Configuration

A Named Standard ACL named "R1_ACL" was configured on the router.

ACL Rules:

1. Deny traffic originating from the HR Department network (192.168.10.0/24).
2. Permit traffic from all other source networks.

The ACL was applied to the router's Server Department-facing interface in the outbound direction.

ACL Commands:
```bash
ip access-list standard R1_ACL
 deny 192.168.10.0 0.0.0.255
 permit any
```

## 🧪 Testing and Verification

The following connectivity tests were performed to verify the ACL configuration.

Source| Destination| Expected Result|
HR Department| IT Department| Allowed
HR Department| Server Department| Denied
IT Department| HR Department| Allowed
IT Department| Server Department| Allowed

## Verification Results

- HR devices can successfully communicate with IT devices.
- HR devices cannot access Server Department devices.
- IT devices can communicate with HR devices.
- IT devices can access Server Department devices.

The ping tests confirmed that the ACL is enforcing the intended access restrictions.

## 🛠️ Technologies Used

- Cisco Packet Tracer 9.0.1
- Cisco IOS CLI
- Named Standard Access Control List
- IPv4 Addressing
- ICMP (Ping) Connectivity Testing

## 📚 Key Learning Outcomes

Through this lab, I gained practical experience with:

- Configuring Named Standard ACLs.
- Understanding ACL wildcard masks.
- Controlling traffic based on source IP addresses.
- Applying ACLs in the inbound and outbound directions.
- Understanding the importance of ACL placement.
- Verifying network access policies through connectivity testing.

## 📁 Project Files

- `01_Packet_Tracer_Lab.pkt` – Cisco Packet Tracer project file.
- `02_Commands.txt` – Router configuration and verification commands.
- `Screenshots/` - Lab configuration pictures in detail.
- `Simulation_Video/` - Lab testing video.
- `README.md` – Lab documentation.

---
Author: Pranav Mahangare
Purpose: Practical CCNA Networking and Access Control List Configuration Practice.
