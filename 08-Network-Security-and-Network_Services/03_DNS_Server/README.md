# DNS Server Configuration and Name Resolution | Cisco Packet Tracer

## 📌 Project Overview

This lab demonstrates the implementation of a DNS (Domain Name System) server in a multi-branch network environment using Cisco Packet Tracer.

A centralized DNS server is configured in Branch 1 to resolve device hostnames into their corresponding IP addresses. Both branches are interconnected through routers, with OSPF configured to establish dynamic routing and enable communication between the networks.

The lab also demonstrates how network devices can use a centralized DNS server to resolve hostnames instead of manually remembering IP addresses.

## 🎯 Objectives

- Configure a DNS server in Cisco Packet Tracer.
- Create DNS A records for network devices.
- Configure DNS server settings on Cisco routers.
- Establish communication between two branch networks.
- Configure OSPF for dynamic routing.
- Test hostname resolution using ping commands.
- Verify end-to-end network connectivity.

## 🖥️ Network Topology

The network consists of two interconnected branches:

Branch 1:

- Router R1
- Layer 2 Switch
- DNS Server – "10.10.10.2"
- DHCP Server – "10.10.10.3"
- PC1 and PC2
- Network: "10.10.10.0/28"

Branch 2:

- Router R2 (DHCP Relay Agent)
- Layer 2 Switch
- PC3, PC4, PC5 and PC6
- Network: "192.168.1.0/28"

WAN Connection:

- R1 to R2
- Network: "111.111.111.0/30"

## 🌐 IP Addressing Scheme

|Device/Interface| IP Address|
|----|----|
|R1 – LAN| 10.10.10.1|
|DNS Server| 10.10.10.2|
|DHCP Server| 10.10.10.3|
|R1 – WAN| 111.111.111.1|
|R2 – WAN| 111.111.111.2|
|R2 – LAN| 192.168.1.1|

## ⚙️ Configuration Details

## 1. Router Configuration

- Assigned IP addresses to router interfaces.
- Enabled interfaces using "no shutdown".
- Configured OSPF on both routers.
- Advertised LAN and WAN networks in OSPF Area 50.
- Configured the DNS server address using the "ip name-server" command.

## 2. DNS Server Configuration

Enabled the DNS service on the server and created the following A records:

Hostname| IP Address| Record Type
dhcp-server| 10.10.10.3| A Record
dns-server| 10.10.10.2| A Record

## 3. DNS Configuration on Routers

Configured both routers to use the centralized DNS server:

"ip name-server 10.10.10.2"

## 4. Connectivity and DNS Verification

Used the following commands from PC command prompts:

- "ping 10.10.10.7"
- "ping dhcp-server"
- "ping dns-server"

Successfully verified hostname resolution and connectivity to the DNS and DHCP servers from the remote branch.

## 🧪 Verification Results

The lab demonstrates:

- OSPF neighbor adjacency successfully established.
- Dynamic routing between both branch networks.
- Successful communication with the DNS server.
- Successful hostname resolution using DNS A records.
- Successful ping responses from the remote branch to the DNS and DHCP servers.

## 🛠️ Technologies Used

- Cisco Packet Tracer 9.0.1
- Cisco IOS CLI
- DNS (Domain Name System)
- OSPF Dynamic Routing
- IPv4 Addressing
- LAN and WAN Networking
- Network Troubleshooting

## 📚 Key Learnings

Through this lab, I gained practical experience in configuring a centralized DNS server, creating DNS resource records, configuring DNS settings on Cisco routers, and verifying hostname resolution across interconnected networks.

This project helped strengthen my understanding of how DNS and dynamic routing work together in a multi-branch network environment.

---

Project Status: Completed

Platform: Cisco Packet Tracer
