# HSRP (Hot Standby Router Protocol) Lab

## 📌 Project Overview

In this lab, I configured HSRP (Hot Standby Router Protocol) using Cisco routers in Cisco Packet Tracer to implement gateway redundancy and improve network availability.

The main objective of this lab was to understand how HSRP provides a backup default gateway when the primary router becomes unavailable.

I configured two routers (Router1 and Router2) connected to a common LAN through two switches. Router1 was configured as the Active Router, while Router2 was configured as the Standby Router.

A virtual IP address was configured and shared between both routers, allowing end devices to use a single default gateway without depending on a specific physical router.

## 🎯 Objectives

- Understand the working principle of HSRP.
- Configure an HSRP group between two routers.
- Configure a virtual IP address for gateway redundancy.
- Set HSRP priority to elect the Active Router.
- Configure the preempt feature.
- Understand Active and Standby router roles.
- Configure EIGRP for dynamic routing between routers.
- Verify network connectivity using ping commands.

## 🖥️ Network Topology

The lab consists of:

- 3 Cisco Routers (Router1, Router2, Router3)
- 2 Switches
- 4 End Devices (Laptops)
- 1 Server

Router1 and Router2 provide redundant gateway services for the LAN, while Router3 provides connectivity to the external network.

## ⚙️ HSRP Configuration Details

|Parameter| Configuration|
|----|----|
|HSRP Group| 1|
|Virtual IP Address| 10.0.0.10|
|Router1 IP| 10.0.0.1|
|Router2 IP| 10.0.0.2|
|Router1 Priority| 150|
|Router2 Priority| 100|
|Active Router| Router1|
|Standby Router| Router2|
|Preempt| Enabled|

## 🔧 Key Configurations

Router1 (Active Router):

- Configured HSRP Group 1.
- Assigned virtual IP address 10.0.0.10.
- Configured priority 150.
- Enabled preempt.

Router2 (Standby Router):

- Configured the same HSRP Group 1.
- Assigned the same virtual IP address 10.0.0.10.
- Configured priority 100.
- Enabled preempt.

Dynamic Routing:

- Configured EIGRP with Autonomous System Number 500.
- Established EIGRP neighbor relationships between the routers.
- Advertised the connected networks.

## 🧪 Verification and Testing

I performed the following verification commands and connectivity tests:

HSRP Verification:
```bash
show standby brief
```

Interface Verification:
```bash
show ip interface brief
```

EIGRP Verification:
```bash
show ip eigrp neighbors
```

Connectivity Testing:
```bash 
ping < ip-address >
```

The verification output confirmed that Router1 was operating as the Active Router and Router2 was operating as the Standby Router.

Successful ping replies also demonstrated connectivity from the end devices to the tested network destinations.

## 📚 Key Learnings

Through this lab, I gained practical experience with:

- First Hop Redundancy Protocols (FHRP).
- HSRP Active and Standby router election.
- HSRP priority and preemption.
- Virtual IP addresses and default gateway redundancy.
- EIGRP dynamic routing configuration.
- Network connectivity verification and troubleshooting.

## 🛠️ Tools Used

- Cisco Packet Tracer 9.0.1
- Cisco IOS CLI
- HSRP
- EIGRP

👨‍💻 Project Type

Author : Pranav Mahangare | Hands-on Networking Lab | Gateway Redundancy | Cisco Routing and Switching

This project was created as part of my practical learning journey in Network Engineering.
