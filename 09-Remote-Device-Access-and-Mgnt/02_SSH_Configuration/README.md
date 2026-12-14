# Remote Device Access Using SSH

## 📌 Project Overview

This lab demonstrates the implementation of Secure Remote Device Access using SSH (Secure Shell) in a multi-site network environment using Cisco Packet Tracer.

The network consists of two geographically separated sites: Headquarter (HQ) and Branch Office (BR1), interconnected through a WAN link. EIGRP is configured to establish dynamic routing between both sites, while SSH provides secure remote management access to network devices.

The primary objective is to enable secure remote access to the branch router without relying on insecure Telnet communication.

## 🖥️ Network Topology

The topology consists of:

- 2 Cisco Routers (R1 and R2)
- 2 Layer 2 Switches
- 9 End Devices (PCs)
- 1 WAN point-to-point connection
- 2 LAN networks (HQ and Branch Office)

## 🌐 IP Addressing Scheme

| Device | Interface/Host |IP Address| Subnet Mask |
|----    |            ----|      ----|-------------|
|R1      | Fa0/0| 172.16.0.1| 255.255.255.192|
|R1| Fa0/1| 177.240.7.1| 255.255.255.252|
|R2| Fa0/0| 192.168.1.1| 255.255.255.240|
|R2| Fa0/1| 177.240.7.2| 255.255.255.252|
|HQ LAN| Network| 172.16.0.0|255.255.255.192|
|Branch LAN| Network| 192.168.1.0|255.255.255.240|
|WAN Link| Network| 177.240.7.0|255.255.255.252|

## End Device Addressing

HQ Network

- PC0: 172.16.0.2
- PC1: 172.16.0.3
- PC2: 172.16.0.4
- PC3: 172.16.0.5
- PC4: 172.16.0.6

Branch Office Network

- PC7: 192.168.1.2
- PC8: 192.168.1.3
- PC6: 192.168.1.4
- PC5: 192.168.1.5

## ⚙️ Technologies & Protocols Implemented

- SSH Version 2: Secure remote device management.
- EIGRP (AS 100): Dynamic routing between HQ and Branch Office.
- IPv4 Addressing: Interface addressing and subnetting.
- WAN Connectivity: Point-to-point router interconnection.
- RSA Encryption: RSA key generation for SSH authentication.
- Local Authentication: Username-based login authentication.

## 🔐 SSH Configuration

SSH was configured on Router R2 to allow secure remote management.

The configuration includes:

1. Configuring the IP domain name.
2. Creating a local username with an encrypted password.
3. Configuring the enable secret.
4. Generating 1024-bit RSA cryptographic keys.
5. Enabling SSH Version 2.
6. Configuring local authentication on console, auxiliary and VTY lines.
7. Restricting VTY access to SSH using "transport input ssh".

## Important SSH Commands
```bash
ip domain-name example.local
username admin secret <password>
enable secret <enable-password>

crypto key generate rsa
ip ssh version 2

line vty 0
 login local
 transport input ssh
```

## 🔄 Dynamic Routing Configuration

EIGRP was configured using Autonomous System Number 100 on both routers.

Router R1:
```bash
router eigrp 100
 network 172.16.0.0
 network 177.240.7.0
```

Router R2:
```bash
router eigrp 100
 network 192.168.1.0
 network 177.240.7.0
```

EIGRP establishes a neighbor relationship over the WAN link and exchanges routing information between both LAN networks.

## 🧪 Connectivity & Verification

The following tests were performed to verify the network implementation:

- Verified interface status using "show ip interface brief".
- Verified SSH service using "show ip ssh".
- Checked active SSH sessions using "show ssh".
- Tested connectivity between end devices using "ping".
- Verified reachability between HQ and Branch Office networks.
- Established a remote SSH session from an HQ PC to the branch router.
- Successfully accessed the router CLI remotely and executed privileged and global configuration commands.

## Verification Commands
```bash
show ip interface brief
show ip route
show ip eigrp neighbors
show ip ssh
show ssh
```

## 🎯 Learning Outcomes

Through this lab, I gained practical experience in:

- Implementing secure remote device management using SSH.
- Understanding SSH authentication and RSA key generation.
- Configuring local username-based authentication.
- Restricting remote access to SSH instead of Telnet.
- Implementing EIGRP dynamic routing.
- Establishing communication between geographically separated LAN networks.
- Troubleshooting connectivity and remote access issues.

## 🛠️ Tools Used

- Cisco Packet Tracer 9.0.1
- Cisco IOS CLI
- SSH Client
- Windows Command Prompt

## 📁 Project Files

- `01_Packet_Tracer_Lab.pkt` – Complete Cisco Packet Tracer lab file.
- `02_Commands.txt` – Configuration commands.
- `README.md` – Lab documentation.
- `Screenshots/` – Network topology and configuration verification screenshots.
- `Simulation_Video/` – Packet tracer simulation video demo.

👨‍💻 Project Status

Completed | Hands-on Networking Lab

This project demonstrates practical knowledge of secure remote device management, dynamic routing, and multi-site network connectivity using Cisco networking technologies.
