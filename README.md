# Linux Iptables Firewall Lab

A practical cybersecurity lab focused on Linux firewall configuration, network access control, and traffic analysis using **iptables**, **Nmap**, and **VirtualBox**.

## Overview

This project explores how to secure an Ubuntu machine by controlling incoming network traffic through iptables firewall rules.

Using Kali Linux as a testing machine, the lab demonstrates how firewall policies affect service accessibility and how network scanning can be used to verify security configurations.

## Lab Environment

| Component | Description |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Target | Ubuntu Linux |
| Testing machine | Kali Linux |
| Firewall | iptables |
| Network scanner | Nmap |
| Network configuration | NAT + Internal Network |

### Network Architecture

The lab uses two VirtualBox network adapters:

- **Adapter 1 — NAT:** Provides internet access.
- **Adapter 2 — Internal Network (`CyberLab`):** Allows isolated communication between Kali and Ubuntu.

| Machine | Internal IP | Role |
|---|---|---|
| Kali Linux | `192.168.100.20` | Security testing |
| Ubuntu | `192.168.100.10` | Firewall target |

## Objectives

- Configure an isolated virtual network.
- Deploy HTTP services on different ports.
- Implement firewall rules using iptables.
- Restrict access based on source IP addresses and destination ports.
- Analyze firewall behavior using Nmap.
- Compare DROP and REJECT actions.
- Monitor incoming traffic through firewall logging.

## Repository Structure

```text
Linux-Iptables-Firewall-Lab/
│
├── README.md
│
└── documentation/
│   ├── virtualbox-isolated-network.md
│   ├── firewall-configuration.md
│   └── observations.md
├── results
    └── iptables-lab-report.pdf
    
```

## Documentation

| Document | Description |
|---|---|
| [VirtualBox Isolated Network](documentation/virtualbox-isolated-network.md) | Network architecture and VM configuration. |
| [Firewall Configuration](documentation/firewall-configuration.md) | iptables rules, commands, and explanations. |
| [Lab Observations](documentation/observations.md) | Experimental results, Nmap scans, and analysis. |
## Practical Results

The practical exercise, including screenshots, command execution, and testing results, is available in the following report:

📄 [iptables-lab-report.pdf](results/iptables-lab-report.pdf)



## Tools & Technologies

- **Linux:** Ubuntu and Kali Linux
- **Firewall:** iptables
- **Network scanning:** Nmap
- **Network analysis:** Wireshark
- **Virtualization:** Oracle VirtualBox
- **Protocols:** TCP, ICMP, HTTP, SSH

## Learning Outcomes

Through this lab, I explored practical Linux firewall administration, network traffic filtering, service exposure, and basic network security testing.

## Disclaimer

This project was developed for educational purposes in an isolated virtual lab. All testing was performed on virtual machines under my control.

---

**Project:** Linux Iptables Firewall Lab  
**Category:** Network Security / Linux Administration