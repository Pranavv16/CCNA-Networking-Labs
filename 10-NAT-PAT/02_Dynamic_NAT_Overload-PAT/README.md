# PAT (Port Address Translation) Configuration Lab

## Overview

In this lab, I configured Port Address Translation (PAT) using Cisco Packet Tracer. PAT allows multiple devices in a private network to communicate with devices in another network by sharing a single public IP address.

I used two routers, two switches, and multiple end devices to understand how PAT works in a network environment.

## Network Topology

The lab consists of:

- 2 Cisco Routers (R1 and R2)
- 2 Switches
- 6 End Devices
- Two separate LAN networks
- One point-to-point connection between the routers

## IP Addressing Scheme

|Device| Interface| IP Address|
|----|----|----|
|R1| Fa0/0| 192.168.1.1/29|
|R1| Fa0/1| 112.112.0.1/30|
|R2| Fa0/0| 192.168.2.1/29|
|R2| Fa0/1| 112.112.0.2/30|

## LAN 1 – 192.168.1.0/29

- PC1: 192.168.1.2
- PC2: 192.168.1.3
- PC3: 192.168.1.4
- Default Gateway: 192.168.1.1

## LAN 2 – 192.168.2.0/29

- Laptop1: 192.168.2.2
- Laptop2: 192.168.2.3
- Laptop3: 192.168.2.4
- Default Gateway: 192.168.2.1

## Configuration Tasks

1. Configured IP addresses on router interfaces.
2. Created a standard named ACL to permit inside network traffic.
3. Configured the inside and outside NAT interfaces on R1.
4. Enabled PAT using the "overload" keyword.
5. Configured static default routes on both routers.
6. Verified PAT translations using Cisco IOS commands.

## PAT Configuration

The following command enables PAT on R1:
```bash
"ip nat inside source list listnat interface fa0/1 overload"
```
This allows multiple inside devices to share the IP address assigned to R1's Fa0/1 interface.

## Verification Commands
```bash
show ip interface brief
show ip route
show access-lists
show ip nat translations
show ip nat statistics
```
## Connectivity Testing

I tested connectivity between devices in both LAN networks using the ping command.

The ping tests were successful, and the NAT translation table displayed multiple ICMP translations using the same outside global IP address.

## Learning Outcomes

- Understanding Network Address Translation (NAT).
- Understanding Port Address Translation (PAT).
- Configuring standard named ACLs.
- Identifying inside and outside NAT interfaces.
- Understanding the purpose of the "overload" keyword.
- Verifying NAT translations and network connectivity.

## Tools Used

- Cisco Packet Tracer 9.0.1
- Cisco IOS CLI
