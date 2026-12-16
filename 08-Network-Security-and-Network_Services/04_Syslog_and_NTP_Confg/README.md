# NTP and Syslog Server Configuration – Cisco Packet Tracer

## Project Overview

This project demonstrates the configuration of NTP (Network Time Protocol) and Syslog Server in a network environment using Cisco Packet Tracer.

The lab consists of two different locations: Headquarters and Branch Office, connected through a point-to-point WAN link. An NTP Server and a Syslog Server are deployed at the Headquarters to provide centralized time synchronization and network event monitoring for both locations.

The primary objective of this lab is to understand how network devices synchronize their clocks with a centralized NTP Server and forward system logs to a centralized Syslog Server.

## Network Topology

The network is divided into two locations:

- Headquarters: Contains Router1, Switch1, Syslog Server, NTP Server, and PC2.
- Branch Office: Contains Router2, Switch2, and four client PCs (PC3, PC4, PC5, and PC6).
- Both routers are connected through a WAN link using a /30 subnet.

##IP Addressing Scheme

|Device| Interface| IP Address|Subnet Mask|
|----|----|----|----|
|Router1| Fa0/0| 10.10.10.1|255.255.255.240|
|Router1| Fa0/1| 112.50.77.1|255.255.255.252|
|Router2| Fa0/0| 192.168.1.1|255.255.255.240|
|Router2| Fa0/1| 112.50.77.2|255.255.255.252|
|Syslog Server| NIC| 10.10.10.2|255.255.255.240|
|NTP Server| NIC| 10.10.10.3|255.255.255.240|
|PC2| NIC| 10.10.10.4|255.255.255.240|
|PC3| NIC| 192.168.1.2|255.255.255.240|
PC4| NIC| 192.168.1.3|255.255.255.240|
|PC5| NIC| 192.168.1.4|255.255.255.240|
|PC6| NIC| 192.168.1.5|255.255.255.240|

Default Gateways:

- Headquarters: 10.10.10.1
- Branch Office: 192.168.1.1

## Technologies and Protocols Used

- Cisco Packet Tracer
- NTP (Network Time Protocol)
- Syslog (System Logging Protocol)
- RIP Version 2
- IPv4 Addressing
- LAN and WAN Connectivity

## Configuration Details

## 1. NTP Server Configuration

- Configured the NTP Server with a static IP address of 10.10.10.3.
- Enabled the NTP service from the server's Services tab.
- Configured both routers to use the centralized NTP Server.
- Used the "ntp server" command to specify the NTP server address.

## 2. Syslog Server Configuration

- Configured the Syslog Server with a static IP address of 10.10.10.2.
- Enabled the Syslog service from the server's Services tab.
- Configured both routers to forward their system logs to the centralized Syslog Server.
- Used the "logging host" command to specify the Syslog Server address.

## 3. Routing Configuration

- Configured RIP Version 2 on both routers.
- Advertised the respective LAN and WAN networks.
- Established communication between Headquarters and Branch Office.

## Verification and Testing

The following tests were performed to verify network connectivity and server accessibility:

- Successfully pinged the Syslog Server (10.10.10.2).
- Successfully pinged the NTP Server (10.10.10.3).
- Successfully pinged a PC in the Branch Office (192.168.1.5).
- Observed router-generated system messages on the Syslog Server.
- Verified router clock information using the "show clock" command.

## Learning Outcomes

Through this lab, I gained practical experience in:

- Configuring and enabling an NTP Server.
- Understanding centralized time synchronization.
- Configuring a Syslog Server for centralized log collection.
- Forwarding router-generated system messages to a Syslog Server.
- Implementing RIP Version 2 for communication between different networks.
- Understanding the importance of centralized monitoring and time management in network administration.

## Tools Used

Cisco Packet Tracer 9.0.1

## Repository Contents

- `01_Packet_Tracer_Lab.pkt` – Cisco Packet Tracer project file.
- `02_Commands.txt` – Router configuration commands used in this lab.
- `Screenshots/` - Devices configuration & verification pictures. 
- `README.md` – Project overview and documentation.

---

This project was created as part of my hands-on networking practice to strengthen my understanding of network administration, monitoring, and troubleshooting.
