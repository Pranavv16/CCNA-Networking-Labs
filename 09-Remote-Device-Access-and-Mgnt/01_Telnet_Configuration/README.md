# Remote Device Access Using Telnet

## 📌 Project Overview

This lab demonstrates how to configure Remote Device Access using Telnet in Cisco Packet Tracer.

The objective is to remotely access and manage a Cisco router from a PC located on a different network using Telnet. Static routing is configured between two routers to establish end-to-end connectivity.

## 🎯 Objectives

- Configure basic router settings and hostname.
- Assign IP addresses to router interfaces.
- Configure static routing between two networks.
- Establish end-to-end connectivity between PCs.
- Configure local username and password authentication.
- Enable remote device access using Telnet.
- Verify remote router management through a PC.

## 🌐 Network Topology

The topology consists of:

- 2 Routers (HQ and BR1)
- 2 Switches
- 9 PCs
- 2 LAN networks
- 1 WAN point-to-point connection

## 📋 IP Addressing Scheme

|Device/Interface| IP Address| Subnet Mask|
|----|----|----|
|HQ Router Fa0/0| 172.16.0.1| 255.255.255.192|
|HQ Router Fa0/1| 215.120.16.1| 255.255.255.252|
|BR1 Router Fa0/0| 192.168.1.1| 255.255.255.240|
|BR1 Router Fa0/1| 215.120.16.2| 255.255.255.252|
|HQ LAN| 172.16.0.0/26| 255.255.255.192|
|BR1 LAN| 192.168.1.0/28| 255.255.255.240|
|WAN Network| 215.120.16.0/30| 255.255.255.252|

## ⚙️ Technologies & Concepts Used

- Cisco Packet Tracer
- Telnet
- Static Routing
- IPv4 Addressing
- Subnetting
- Local Authentication
- Remote Router Management

## 🔧 Configuration Overview

1. Interface Configuration

   Configured IP addresses on router interfaces and enabled them using the "no shutdown" command.

2. Static Routing

   Configured static routes to establish communication between the HQ and BR1 LAN networks.

HQ Router:

   ip route 192.168.1.0 255.255.255.240 215.120.16.2

BR1 Router:

   ip route 172.16.0.0 255.255.255.192 215.120.16.1

3. Telnet Configuration

   Configured local user authentication and enable password on the BR1 router.

   username admin secret <password>
   enable secret <password>

   line vty 0
   login local

4. Remote Access Verification

   From a PC in the HQ network, executed the following command:

   telnet 215.120.16.2

   Entered the configured username and password to establish a remote Telnet session with the BR1 router.

## 🧪 Verification Commands

The following commands were used to verify the configuration:
```bash
show ip interface brief
show ip route
show running-config
```

Connectivity was verified using:
ping < ip-addresss >

## ✅ Lab Result

- Successfully established connectivity between HQ and BR1 networks.
- Verified static routing between both LANs.
- Successfully accessed the BR1 router remotely using Telnet.
- Verified local username authentication and privileged EXEC access.

## 📚 Learning Outcome

This lab helped me understand how Telnet works, how to configure remote access on Cisco routers, and how static routing enables remote device management across different networks.
