# Static Numbered ACL Lab

## 📌 Project Overview

This lab demonstrates the implementation of a Standard Numbered Access Control List (ACL) in Cisco Packet Tracer to control communication between two departments: Account and Sales.

The objective is to restrict access to the Account Department's server from outside networks while allowing other devices in both departments to communicate normally.

## 🎯 Lab Objectives

- Configure routing between two different department networks using EIGRP.
- Implement a Standard Numbered ACL (ACL 50).
- Deny access to the Account Server (10.10.10.5) from outside networks.
- Permit other devices in the Account Department to communicate normally.
- Verify ACL functionality through connectivity testing.

## 🖥️ Network Topology

The lab consists of the following devices:

- 2 Cisco Routers (R1 and R2)
- 2 Switches
- 4 Account Department end devices
- 4 Sales Department end devices
- 1 Account Department Server

## IP Addressing

|Device| IP Address|Subnet Mask|
|----|----|-----|
|R1 – Fa0/0| 180.180.0.1|255.255.255.252|
|R1 – Fa0/1| 10.10.10.1|255.255.255.248|
|R2 – Fa0/0| 180.180.0.2|255.255.255.252|
|R2 – Fa0/1| 192.168.20.1|255.255.255.248|
|Account Laptop 0| 10.10.10.2|255.255.255.248|
|Account Laptop 1| 10.10.10.3|255.255.255.248|
|Account PC 3| 10.10.10.4|255.255.255.248|
|Account Server| 10.10.10.5|255.255.255.248|
|Sales Laptop 2| 192.168.20.2|255.255.255.248|
|Sales Laptop 3| 192.168.20.3|255.255.255.248|
|Sales Laptop 4| 192.168.20.4|255.255.255.248|
|Sales Laptop 5| 192.168.20.5|255.255.255.248|

## ⚙️ Technologies & Concepts Used

- Cisco Packet Tracer
- Cisco IOS CLI
- Standard Numbered Access Control List
- EIGRP Routing (AS 100)
- IPv4 Addressing
- Wildcard Masks
- Traffic Filtering
- Network Connectivity Testing

## 🔐 ACL Configuration

A Standard Numbered ACL (50) was configured on Router R1.

The following rules were implemented:

1. Deny traffic originating from the Account Server (10.10.10.5).
2. Permit traffic originating from the Account Department network (10.10.10.0/24).

The ACL was applied inbound on Router R1's FastEthernet0/1 interface.

This filters traffic entering R1 from the Account Department LAN.

## 🧪 Verification & Results

Connectivity was tested using the "ping" command from devices in both departments.

Account Department

- Account devices can communicate with the Account Server.
- Account devices can communicate with devices in the Sales Department.
- Normal connectivity within the department is maintained.

Sales Department

- Sales devices can communicate with their default gateway.
- Sales devices can communicate with other Account Department computers.
- Access to the Account Server (10.10.10.5) is blocked because its return traffic is denied by the ACL.

## 📸 Lab Screenshots

This repository includes screenshots showing:

- Complete network topology.
- Router R1 ACL configuration.
- Router R2 interface and EIGRP configuration.
- Connectivity testing from the Sales Department.
- Connectivity testing from the Account Department.

## 📁 Repository Contents

- `01_Packet_Tracer_Lab.pkt` – Cisco Packet Tracer project file.
- `02_Commands.txt` – Router configuration commands used in the lab.
- `Screenshots/` - Lab configuration pictures in detail.
- `Simulation_Video/` - Lab testing demo video.
- `README.md` – Lab overview and documentation.

## 📚 Key Learning Outcomes

Through this lab, I gained practical experience with:

- Configuring and applying Standard Numbered ACLs.
- Understanding ACL processing and implicit deny.
- Using wildcard masks to identify network ranges.
- Controlling traffic based on source IP addresses.
- Applying ACLs in the correct direction on router interfaces.
- Verifying network access restrictions using ping tests.

---

Lab Status: Successfully configured and tested in Cisco Packet Tracer.
