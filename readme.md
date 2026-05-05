# SaintLeo University — Network Infrastructure Project

Enterprise-grade network infrastructure designed and built from scratch 
on real Cisco hardware as part of the Master of Science in Cybersecurity 
program at Saint Leo University.

## Project Overview

This project involved implementing a complete dual-firewall DMZ architecture 
following enterprise security principles. Every component was configured, 
tested, and documented on physical equipment.

## Architecture
Internet
|
Main Router (AX6000)
|
Edge Router — Cisco IOS
|
DMZ Firewall — Cisco ASA 5520
|                    |
DMZ Zone            Internal Firewall — Cisco ASA 5510

Web Server                |
DNS Server          Internal Zone
- Active Directory
- Database Server
- User Workstations


## Technologies Used

| Category | Technology |
|----------|-----------|
| Routing | Cisco IOS Router |
| Firewall (DMZ) | Cisco ASA 5520 |
| Firewall (Internal) | Cisco ASA 5510 |
| DNS | BIND9 — Split-view configuration |
| Web Server | Apache 2.4 on Ubuntu 24.04 |
| Identity | Windows Server 2022 Active Directory |
| Database | PostgreSQL on Ubuntu 24.04 |
| Virtualization | Proxmox |
| Process Manager | PM2 |
| Frontend | React + Vite |
| Backend | Node.js + Express |

## What Was Configured

- Dual-firewall DMZ architecture with ACLs, static NAT, and routing
- BIND9 DNS with split-view — internal clients get private IPs, 
  external clients get public IP
- Apache Virtual Hosts hosting two live web applications
- Windows Server 2022 Active Directory domain (saintleo.lan)
- Group Policy Objects — password policy, roaming profiles, 
  drive mapping, USB restrictions, screen lock, audit logging
- PostgreSQL database accessible only from web server via 
  explicit firewall rules
- Full port forwarding chain from public IP through two 
  firewalls to internal servers
- PM2 process management for Node.js applications
- Proxmox virtualization for DMZ and internal servers

## Live Demo

SLU Drone Club website (React + Node.js):  
https://sludrone.onrender.com

## Documentation

See `Network_Overview_PUBLIC.pdf` for the full architecture 
overview with diagrams, zone design, technology breakdown, 
and security summary.

## Author

Ramadan Bregu  
Master of Science in Cybersecurity  
Saint Leo University
