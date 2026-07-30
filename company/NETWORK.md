# Northstar Solutions
## Network Infrastructure

This document provides an overview of the Northstar Solutions network environment used throughout the Enterprise IT Support Lab.

---

# Office Locations

## Headquarters

Mississauga, Ontario

Approximately 200 employees

---

## Branch Office

Oakville, Ontario

Approximately 50 employees

---

# Internet Connection

Primary ISP

Bell Business Internet

Connection Speed

• 2 Gbps Fibre

Backup Internet

• Rogers Business Internet
• Automatic failover

---

# Network Topology

```
                Internet
                    │
          Next-Generation Firewall
                    │
              Core Network Switch
          ┌─────────┼─────────┐
          │         │         │
      Servers     Wi-Fi    User Devices
          │         │         │
     Active      Laptops   Desktops
    Directory    Phones    Printers
```

---

# IP Addressing

| Network | Subnet |
|----------|--------|
| Headquarters | 10.10.0.0/16 |
| Branch Office | 10.20.0.0/16 |
| VPN Clients | 10.30.0.0/24 |
| Servers | 10.10.1.0/24 |
| Printers | 10.10.2.0/24 |

---

# DHCP

DHCP automatically assigns IP addresses to user devices.

DHCP Server

NS-SRV-001

Address Pool

10.10.10.100

through

10.10.10.250

---

# DNS

Internal DNS

NS-SRV-001

Secondary DNS

Cloud-based Microsoft DNS

Purpose

• Resolve computer names
• Resolve server names
• Resolve Active Directory services

---

# Active Directory Domain

northstarsolutions.local

Authentication

• Active Directory
• Microsoft Entra ID (Hybrid)

---

# VLANs

| VLAN | Purpose |
|-------|----------|
| VLAN 10 | User Devices |
| VLAN 20 | Servers |
| VLAN 30 | Printers |
| VLAN 40 | Voice |
| VLAN 50 | Guest Wi-Fi |
| VLAN 99 | Network Management |

---

# Wireless Networks

## Northstar-Corp

Company-managed wireless network

Authentication

WPA3 Enterprise

---

## Northstar-Guest

Guest wireless network

Internet only

No access to company resources

---

# VPN

Remote employees connect using:

Cisco AnyConnect Secure Client

Authentication

• Microsoft Entra ID
• Multi-Factor Authentication (MFA)

---

# Firewall

Next-Generation Firewall

Responsibilities

• Internet security
• VPN access
• Web filtering
• Intrusion prevention
• Malware protection

---

# Core Infrastructure

## Servers

• Active Directory
• File Services
• Print Services
• Windows Server Update Services (WSUS)
• Hyper-V Virtualization

---

## Network Equipment

• Managed Layer 3 Switches
• Managed PoE Access Switches
• Wireless Access Points

---

# Monitoring

IT monitors

• Internet connectivity
• Server health
• Disk space
• Backup status
• Network performance
• VPN availability

---

# Common Troubleshooting Tools

Enterprise IT Support Analysts regularly use:

Windows Command Prompt

```
ipconfig
ping
tracert
nslookup
hostname
```

PowerShell

```
Test-NetConnection
Get-NetIPAddress
Resolve-DnsName
Get-ComputerInfo
```

---

# Network Documentation Owner

Northstar Solutions
Information Technology Department
