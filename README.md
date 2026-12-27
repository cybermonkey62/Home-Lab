# Home Lab

A small home lab for practicing system administration, networking, and security. It runs on its own network, separate from the home network, and can be managed remotely over a private VPN.

## What it does

- Runs virtual machines and containers on Proxmox VE
- Provides a Windows Server 2025 domain with Active Directory and DNS
- Filters ads and trackers for the lab with Pi-hole
- Monitors services with Uptime Kuma and sends phone alerts through ntfy
- Allows secure remote management with Tailscale and no router ports opened for it

## Network diagram

```mermaid
flowchart TD
    NET[Internet] --> HOME[Home router]
    HOME --> RT[GL.iNet Beryl AX<br/>Lab router and Tailscale subnet router]
    RT --> SW[TP-Link 8-port switch]
    SW --> PVE

    subgraph PVE[HP EliteDesk 800 G4 Mini, Proxmox VE]
        PH[Pi-hole<br/>container]
        UK[Uptime Kuma<br/>container]
        DC[LAB-DC01<br/>Windows Server 2025 VM]
    end

    DC -->|Internet lookups| PH
    UK -->|Alerts through ntfy| PHONE[Phone]
    LAP[Laptop, off-site] -.->|Tailscale VPN| RT
```

## Hardware

| Device | Role | Details |
|---|---|---|
| HP EliteDesk 800 G4 Mini | Proxmox VE host | Core i5-8500T, 16 GB RAM, two 500 GB-class NVMe SSDs |
| GL.iNet Beryl AX | Lab router | Separates the lab from the home network |
| TP-Link Easy Smart switch | Wired connections | 8 ports |
| Raspberry Pi 5 | Rack device | 4 GB RAM |
| Tecmojo 10-inch rack | Enclosure | 6U, with a 12-port Cat6 patch panel |

## Services

| Service | Type | Purpose |
|---|---|---|
| LAB-DC01 | Virtual machine | Active Directory domain controller and DNS for `lab.internal` |
| Pi-hole | Container | DNS filtering, and the upstream DNS server for LAB-DC01 |
| Uptime Kuma | Container | Service monitoring and alerts |

## Documentation

- [Active Directory setup](active-directory.md)
- [Remote access with Tailscale](remote-access.md)
- [Troubleshooting log](troubleshooting.md)

## Skills practiced

Virtualization, Windows Server, Active Directory, DNS, PowerShell, Linux containers, VPN and subnet routing, monitoring, backups, and technical documentation.

IP addresses and account details are left out of this repository on purpose.
