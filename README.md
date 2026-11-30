# HomeLab - November 12th, 2026

This homelab simulates a small network with a router, an attacker machine, a domain controller, and a client. It runs on VMware Workstation Pro using four virtual machines: an Ubuntu router (fw01), a Kali attacker (kali01), a Windows Server 2025 domain controller (dc01), and a Windows 11 client (ws01). Each machine sits on its own subnet, and all traffic between them passes through fw01.

### Network Diagram
```mermaid
flowchart TB
    Internet((Internet)) --- Host[Host PC / VMware NAT]
    Host ---|ens33 192.168.106.130| fw01[fw01 - Router]
    fw01 ---|10.10.10.0/24 seg-attacker| kali01[kali01 - Attacker]
    fw01 ---|10.10.20.0/24 seg-users| ws01[ws01 - Client]
    fw01 ---|10.10.30.0/24 seg-servers| dc01[dc01 - Domain Controller]
```

### Machine List
| Role | VM Name | Hostname | OS | Version | 
|---|---|---|---|---|
| Router | Ubuntu fw01 | fw01| Ubuntu Server | 26.04.1 LTS |
| Attacker | Kali01 | kali01 | Kali Linux | 2026.3 | 
| Client | Windows ws01 | ws01| Windows 11 Pro | 26H2 | 
| Domain Controller | Windows Server 2025 dc01 | dc01| Windows Server 2025 | 2025 Standard Evaluation |

### IP Addressing
| Host | Segment | IP | Gateway | DNS |
|---|---|---|---|---|
| fw01 | WAN / attacker / users / servers | DHCP / 10.10.10.1 / 10.10.20.1 / 10.10.30.1 | — | — |
| kali01 | seg-attacker | 10.10.10.50 | 10.10.10.1 | 8.8.8.8 |
| ws01 | seg-users | 10.10.20.10 | 10.10.20.1 | 10.10.30.10 |
| dc01 | seg-servers | 10.10.30.10 | 10.10.30.1 | 127.0.0.1 |

## Phase 1: Setup/Initialization

Click [here](/setup.md) to follow the steps to setup and configure the Virtual Machines.

## Roadmap

- [x] **Phase 1: Setup and Initialization:** build VMs, segment the network, routing/NAT, create domain, join client ([write-up](setup.md))
- [ ] **Phase 2: Firewall Rules:** restrict traffic on fw01 so each subnet only reaches what it needs
- [ ] **Phase 3: Populate Active Directory:** add users, groups, and GPOs, plus some intentional misconfigurations to attack
- [ ] **Phase 4: Recon and Enumeration:** scan and map the network and domain from kali01
- [ ] **Phase 5: Attacks:** e.g. password spraying, Kerberoasting, AS-REP roasting
- [ ] **Phase 6: Detection and Logging:** collect logs to see the attacks from the defender side
- [ ] **Phase 7: Hardening:** fix what was exploited and re-test