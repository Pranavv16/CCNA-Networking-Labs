# DHCP Relay Agent Configuration Lab

## 📌 About This Project

In this project, I configured a DHCP Relay Agent using Cisco Packet Tracer.

The main objective of this lab is to understand how devices in different networks can receive IP addresses from a single DHCP server.

I created two branches connected through two routers. The DHCP server is placed in Branch 1, while the devices in Branch 2 receive their IP addresses from the same DHCP server with the help of a DHCP Relay Agent.

## 🖥️ Network Topology

The network consists of:

 -2 Cisco Routers (R1 and R2)
 -2 Switches
 -1 DHCP Server
 -7 PCs (3 in Branch 1 and 4 in Branch 2)

## 🌐 IP Addressing Scheme

|    Device     | Network/IP Address |   Subnet Mask   |
|  ------------ |  ----------------- |  -------------  |
| R1 (Branch 1) |    	10.10.10.1	    | 255.255.255.240 |
|  DHCP Server  |	    10.10.10.2     | 255.255.255.240 |
| R2 (Branch 2) |   	172.20.20.1	    | 255.255.255.240 | 
|    R1 WAN	    |     180.180.50.1	  | 255.255.255.252 |
|    R2 WAN	    |     180.180.50.2	  | 255.255.255.252 |
|   Branch 1    |  Net  10.10.10.0   | 255.255.255.240 |
|   Branch 2    |  Net  172.20.20.0  | 255.255.255.240 |

## ⚙️ Technologies Used

-Cisco Packet Tracer
-DHCP (Dynamic Host Configuration Protocol)
-DHCP Relay Agent (ip helper-address)
-EIGRP Routing Protocol
-Cisco IOS CLI

## 🔧 Configurations Commands

1. DHCP Relay Agent

The important command here is ip helper-address. It forwards DHCP requests from Branch 2 to the DHCP server located in Branch 1.

ip helper-address 10.10.10.2

2. DHCP Server Configuration

Configured two DHCP pools on the server.

Pool 1 – Branch 1

Pool Name: serverPool
Default Gateway: 10.10.10.1
Start IP Address: 10.10.10.0
Subnet Mask: 255.255.255.240
Maximum Users: 16

Pool 2 – Branch 2

Pool Name: serverPool2
Default Gateway: 172.20.20.1
Start IP Address: 172.20.20.0
Subnet Mask: 255.255.255.240
Maximum Users: 16

## 📸 Screenshots

1. Network Topology

2. Router 1 Configuration

3. Router 2 DHCP Relay Agent Configuration

4. DHCP Server IP Pools

5. Branch1 PC Ip Distribution 

6. Branch2 PC IP Distribution

7. Ping Verification
 
## 🎯 What I Learned

Through this lab, I learned:

-How DHCP works in a network.
-How to configure DHCP pools on a Cisco server.
-How to configure a DHCP Relay Agent using ip helper-address.
-How to configure EIGRP routing between two routers.
-How to assign IP addresses to devices in different networks using a centralized DHCP server.
-How routers forward DHCP requests between different networks.

## 🛠️ How to Run This Project

1.Download or clone this repository.
2.Open Cisco Packet Tracer.
3.Open the 01_Packet_Tracer.pkt file.
4.Check the router, switch, and server configurations.
5.Connect the PCs and test DHCP IP assignment.

## 👨‍💻 Author

Created as a hands-on networking lab to practice DHCP Relay Agent configuration using Cisco Packet Tracer.

Thanks for visiting my repository! 😊
