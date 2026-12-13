# HSRP Gateway Redundancy Using Cisco Packet Tracer

## 📌 Project Overview

This project demonstrates the implementation of Hot Standby Router Protocol (HSRP) for gateway redundancy using Cisco Packet Tracer.

The primary objective of this lab is to understand how network availability can be improved by configuring redundant default gateways. Two routers are configured with HSRP, where one router operates as the Active Router and the other as the Standby Router.

The lab also incorporates Enhanced Interior Gateway Routing Protocol (EIGRP) to enable dynamic routing between the routers.

## 🎯 Project Objectives

Understand the working principles of HSRP.
Configure Active and Standby gateway routers.
Implement gateway redundancy using a virtual IP address.
Configure HSRP priority and preemption.
Implement EIGRP for dynamic routing.
Understand how first-hop redundancy improves network availability.

## 🖥️ Network Topology

The network topology consists of:

3 Routers (Router1, Router2, Router3)
2 Switches
4 End Devices (Laptops)
1 Server

## 🌐 IP Addressing Scheme
| Device	| Interface	| IP Address |
| ------- | --------- | ---------- |
| Router1	| Fa0/0	    |  10.0.0.1  | 
| Router1	| Fa0/1	    |  12.0.0.1  |
| Router2	| Fa0/0	    |  10.0.0.2  |
| Router2	| Fa0/1	    |  11.0.0.1  |
| Router3	| Fa0/0	    |  12.0.0.2  |
| Router3	| Fa0/1	    |  11.0.0.2  |
| Router3	| Fa1/0	    |  13.0.0.1  |

LAN Network: 10.0.0.0/28

HSRP Virtual Gateway: 10.0.0.10

## ⚙️ HSRP Configuration

HSRP is configured between Router1 and Router2 on their LAN-facing interfaces.

Router1:
```bash
interface fastethernet 0/0
 standby 1 ip 10.0.0.10
 standby 1 priority 150
 standby 1 preempt
```

Router2:

```bash
interface fastethernet 0/0
 standby 1 ip 10.0.0.10
 standby 1 priority 100
 standby 1 preempt
```

Router1 – Active Router
Parameter	Configuration
Interface	FastEthernet0/0
IP Address	10.0.0.1
HSRP Group	1
Priority	150
Preemption	Enabled
Virtual IP	10.0.0.10
HSRP State	Active

Router2 – Standby Router
Parameter	Configuration
Interface	FastEthernet0/0
IP Address	10.0.0.2
HSRP Group	1
Priority	100
Preemption	Enabled
Virtual IP	10.0.0.10
HSRP State	Standby

## 🔍 Verification Commands

The following Cisco IOS commands are useful for verifying the configuration:

```bash
show standby brief
show running-config
```
The show standby brief command confirms the HSRP status.

## 📂 Project Structure
text
HSRP-Gateway-Redundancy-Lab/
│
├── 01_Packet_Tracer_Lab.pkt
│
├── Screenshots/
│    ├── 01_Network_Topology.png
│    ├── 02_R1_HSRP_Active.png
│    ├── 03_R2_HSRP_Standby.png
|    ├── 04_R3_Config.png
│    └── 05_Ping_Verification.png
│
├── Simulation_Video/
|    └──HSRP_Gateway_Redundancy_Demo.mp4
│
└── README.md

## 🛠️ Tools & Technologies
Cisco Packet Tracer
Cisco IOS
HSRP
EIGRP
IP Addressing and Subnetting
Networking Fundamentals

## 📚 Key Learning Outcomes

Through this hands-on lab, I gained practical experience in:

Configuring HSRP for first-hop gateway redundancy.
Understanding Active and Standby router roles.
Implementing HSRP priority and preemption.
Configuring EIGRP dynamic routing.
Understanding virtual IP addresses in gateway redundancy.
Working with Cisco IOS command-line configurations.
Understanding the importance of network availability and fault tolerance.

This project was created as part of my hands-on learning journey in Computer Networking and Cisco networking technologies.

Author : Pranav Mahangare 
Domain : CCNA
