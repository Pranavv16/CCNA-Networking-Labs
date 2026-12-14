# Router-Based DHCP Server Configuration

## Project Overview

This lab demonstrates how to configure a Cisco Router as a DHCP Server to dynamically assign IPv4 addresses to multiple client devices within a LAN.

The router provides IP addressing information to connected PCs through a DHCP pool, eliminating the need for manual IP configuration on individual devices.

The implementation is performed using Cisco Packet Tracer.

## Network Topology

Network Architecture:

Router (R1) → Layer 2 Switch → PC1 | PC2 | PC3 | PC4

Network Devices:

- 1 × Cisco Router
- 1 × Layer 2 Switch
- 4 × PCs
- Copper Straight-Through Cables

##  IP Addressing Scheme

|Parameter| Details|
|----|----|
|Network Address| 192.168.1.0|
|Subnet Mask| 255.255.255.240|
|Default Gateway| 192.168.1.1|
|DHCP Pool Name| R1pool|
|DHCP Address Range| 192.168.1.1 – 192.168.1.14|
|Total Usable Addresses| 14|
|Client Devices| 4|

## Configuration Tasks

The following configurations were performed:

1. Changed the router hostname to R1.
2. Configured the router's FastEthernet0/0 interface.
3. Assigned the gateway IP address 192.168.1.1/28.
4. Enabled the router interface using "no shutdown".
5. Created a DHCP pool named R1pool.
6. Configured the DHCP network address and subnet mask.
7. Configured the default gateway using the "default-router" command.
8. Enabled DHCP on all four client PCs.

## DHCP Configuration

The router was configured to perform the following DHCP functions:

- Maintain a DHCP address pool.
- Dynamically allocate IPv4 addresses.
- Provide the subnet mask to clients.
- Distribute the default gateway information.
- Maintain DHCP lease information.

## Verification and Testing

The following command was used to verify the DHCP pool:
```bash
show ip dhcp pool
```
Observed Results:

Verification Parameter| Result|
|----|----|
|DHCP Pool| R1pool|
|Total Addresses| 14|
|Leased Addresses| 4|
|Excluded Addresses| 0|
|Connected DHCP Clients| 4|

All four PCs successfully obtained their IPv4 configurations dynamically from the router.

## Key Concepts Practiced

- Dynamic Host Configuration Protocol (DHCP)
- Cisco Router as a DHCP Server
- DHCP Pool Creation and Management
- IPv4 Address Allocation
- Subnetting (/28)
- Default Gateway Assignment
- DHCP Lease Verification

## Tools and Technologies

|Tool/Technology| Purpose|
|----|----|
|Cisco Packet Tracer 9.0.1| Network Simulation|
|Cisco IOS CLI| Router Configuration|
|DHCP| Dynamic IP Address Assignment|
|IPv4| Network Addressing|

## Lab Outcome

Successfully implemented a router-based DHCP server that dynamically distributes IPv4 configurations to four client PCs through a Layer 2 switch.

This practical exercise demonstrates the implementation and verification of centralized IP address management in a small LAN environment.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Lab Topic: DHCP Server Configuration 
Platform: Cisco Packet Tracer
Status: Successfully Completed
