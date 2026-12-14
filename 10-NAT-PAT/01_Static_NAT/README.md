# Static NAT Configuration

## Project Overview
This lab demonstrates Static Network Address Translation (Static NAT) using Cisco routers in Packet Tracer.

Static NAT is configured on Router1 to map private IP addresses of internal servers to public IP addresses. This allows external clients to access internal servers using their respective public IP addresses.

A DNS server is also configured with the public NAT IP addresses of the servers. This allows PCs on the external network to access the servers using their domain names instead of remembering IP addresses.

## Network Topology

The topology consists of:
- 2 Cisco Routers (R1 and R2)
- 1 Switch
- 4 Internal Servers
- 1 External Switch
- 3 PCs
- 1 DNS Server

## IP Addressing

### 1. Internal Network – Server Network

| Device | IP Address |
|---|---|
| R1 Fa0/1 | 172.16.0.1/29 |
| Server1 | 172.16.0.2/29 |
| Server2 | 172.16.0.3/29 |
| Server3 | 172.16.0.4/29 |
| Server4 | 172.16.0.5/29 |

Default Gateway for all servers: `172.16.0.1`

### 2. Public Network – Router Connectivity

| Device | Interface | IP Address |
|---|---|---|
| R1 | Fa0/0 | 170.170.0.1/29 |
| R2 | Fa0/1 | 170.170.0.2/29 |

### 3. External Network

| Device | IP Address |
|---|---|
| R2 Fa0/0 | 192.168.1.1/29 |
| PC1 | 192.168.1.2/29 |
| PC2 | 192.168.1.3/29 |
| PC3 | 192.168.1.4/29 |
| DNS Server | 192.168.1.5/29 |

Default Gateway for external PCs and DNS Server: `192.168.1.1`

## Static NAT Mapping

The following static NAT mappings are configured on R1:

| Internal Local IP | Inside Global IP |
|---|---|
| 172.16.0.2 | 170.170.0.3 |
| 172.16.0.3 | 170.170.0.4 |
| 172.16.0.4 | 170.170.0.5 |
| 172.16.0.5 | 170.170.0.6 |

## DNS Configuration

The DNS Server is configured with A records that map each server's name to its corresponding public NAT IP address.

- Server1 → 170.170.0.3
- Server2 → 170.170.0.4
- Server3 → 170.170.0.5
- Server4 → 170.170.0.6

This allows external PCs to resolve server names to their public NAT addresses.

## Routing Configuration

- R1 is configured with a default static route pointing towards R2.
- R2 is configured with a default static route pointing towards R1.

## Technologies and Concepts Practiced

- Static Network Address Translation (Static NAT)
- Inside and Outside NAT Interfaces
- Private-to-Public IP Address Mapping
- Static Default Routing
- DNS Configuration and Name Resolution
- Network Connectivity and Troubleshooting

## Verification Commands

The following commands can be used to verify the configuration:

**On R1:**
- `show ip interface brief`
- `show running-config | include ip nat`
- `show ip nat translations`
- `show ip nat statistics`
- `show ip route`

**On R2:**
- `show ip interface brief`
- `show ip route`

**On External PCs:**
- `ping 170.170.0.3`
- `ping 170.170.0.4`
- `ping 170.170.0.5`
- `ping 170.170.0.6`
- `ping server1` (using the configured DNS name)

## Learning Outcome

Through this lab, I practiced configuring Static NAT to make internal servers accessible through public IP addresses. I also learned how DNS name resolution works with public NAT addresses and how static routing enables communication between internal and external networks.
