# Switch Port Security Configuration

## 📌 Project Overview
In this lab, I configured **Port Security** on a Cisco switch using Cisco Packet Tracer. The objective was to secure switch access ports by controlling which MAC addresses are allowed to communicate through each port.

I practiced Sticky MAC Address Learning, Static MAC Address Configuration, and different Port Security Violation Modes.

## 🎯 Concepts Practiced

- Switch Port Security
- Sticky MAC Address Learning
- Static Secure MAC Address Configuration
- Maximum Secure MAC Address Limit
- Port Security Violation Modes:
  - Restrict
  - Shutdown
- Access Port Configuration
- Interface Range Configuration

## ⚙️ Configuration Details

| Interfaces | MAC Address Method | Maximum MAC | Violation Mode |
|---|---|---|---|
| Fa0/1 – Fa0/10 | Sticky | 1 | Restrict |
| Fa0/11 – Fa0/20 | Sticky | 1 | Shutdown |
| Fa0/21 | Static | 1 | Restrict |
| Fa0/22 | Static | 1 | Shutdown |

## 🔧 Configuration Commands

### 1. Sticky MAC Address Configuration (Fa0/1 – Fa0/10)

```bash
interface range fa0/1-10
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security violation restrict
switchport port-security mac-address sticky
```

### 2. Sticky MAC Address Configuration (Fa0/11 – Fa0/20)

```bash
interface range fa0/11-20
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security violation shutdown
switchport port-security mac-address sticky
```

### 3. Static MAC Address Configuration (Fa0/21)

```bash
interface fa0/21
switchport mode access
switchport port-security
switchport port-security mac-address 000c.cfce.7e11
switchport port-security maximum 1
switchport port-security violation restrict
```

### 4. Static MAC Address Configuration (Fa0/22)

```bash
interface fa0/22
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address 0002.163e.82c0
switchport port-security violation shutdown
```

## 📖 Port Security Violation Modes

**1. Restrict Mode**
- Drops packets from unauthorized MAC addresses.
- Increments the security violation counter.
- Keeps the interface operational.

**2. Shutdown Mode**
- Places the interface into the error-disabled state when a security violation occurs.
- Blocks traffic on the affected interface until recovery.

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## 📂 Repository Contents

- `Port-Security.pkt` – Packet Tracer lab file.
- `README.md` – Lab overview and configuration details.
- `Commands.txt` – Switch configuration commands.
- `Screenshots/` – Configuration screenshots.
- `Simulation_Videos/` - Packet tracer simulation port-seecurity verification videos.

## 🎓 Learning Outcome

Through this practical lab, I gained hands-on experience configuring switch port security using sticky and static MAC address methods. I also practiced different violation modes to understand how switches control unauthorized device access.

---
