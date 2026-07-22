# Network Intrusion Detection System using Suricata

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Project Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)

> A hands-on cybersecurity project demonstrating the setup, configuration, and testing of a Network Intrusion Detection System (IDS) using Suricata in a virtual lab environment.

---

# Overview

This project focuses on implementing a Network Intrusion Detection System (IDS) using Suricata within a VirtualBox-based lab environment. It demonstrates how network traffic can be monitored, malicious activities detected, and security incidents analyzed using industry-standard open-source tools.

The project covers the complete workflow from environment setup to attack simulation, packet analysis, IDS rule creation, and incident documentation.

---

# Features

- Virtual cybersecurity lab using VirtualBox
- Kali Linux and Ubuntu Server deployment
- Suricata IDS installation and configuration
- Custom detection rule creation
- SSH brute-force attack detection
- TCP port scan detection
- ICMP ping sweep detection
- Wireshark packet analysis
- Real-time security monitoring
- Incident documentation and log analysis

---

# Repository Structure

```
.
├── README.md
├── Network_IDS_Project_Guide.md
├── TROUBLESHOOTING.md
├── Project_Summary.md
├── images/
└── LICENSE
```

---

# Technologies Used

- Suricata IDS
- Wireshark
- Kali Linux
- Ubuntu Server
- VirtualBox
- Nmap
- Hydra
- Linux Command Line

---

# Prerequisites

Before starting, ensure you have:

- Computer with at least 8GB RAM (16GB recommended)
- 50GB free disk space
- Stable internet connection
- VirtualBox installed
- Kali Linux Virtual Machine
- Ubuntu Server Virtual Machine
- Basic understanding of networking concepts

---

# Project Workflow

## Phase 1 – Environment Setup

- Install VirtualBox
- Configure Kali Linux VM
- Configure Ubuntu Server VM

## Phase 2 – Network Configuration

- Configure isolated virtual network
- Install and configure Suricata
- Verify network connectivity

## Phase 3 – IDS Rule Development

- Create custom detection rules
- Configure rule files
- Validate IDS configuration

## Phase 4 – Attack Simulation

- Simulate SSH brute-force attacks
- Perform TCP SYN scans
- Generate ICMP traffic
- Verify IDS alerts

## Phase 5 – Analysis and Documentation

- Capture traffic using Wireshark
- Analyze generated alerts
- Create incident reports
- Improve detection rules

---

# Detection Capabilities

The configured IDS is capable of detecting:

- SSH brute-force attempts
- TCP SYN port scans
- ICMP ping sweeps
- Suspicious HTTP requests
- Custom rule-based network events

---

# Skills Demonstrated

- Network Security
- Intrusion Detection Systems
- Packet Analysis
- Linux Administration
- Security Monitoring
- Threat Detection
- Incident Response
- Network Traffic Analysis
- Security Rule Development
- Cybersecurity Lab Setup

---

# Learning Outcomes

After completing this project, you will understand:

- Network traffic monitoring
- IDS deployment and configuration
- Suricata rule creation
- Security event analysis
- Packet inspection using Wireshark
- Basic attack simulation
- Security log analysis
- Incident documentation

---

# Quick Start

Clone the repository:

```bash
git clone https://github.com/<your-github-username>/network-intrusion-detection-system.git
```

Navigate into the project:

```bash
cd network-intrusion-detection-system
```

Open:

```
Network_IDS_Project_Guide.md
```

Follow the setup instructions to build the IDS lab.

---

# Documentation

The repository includes:

- Complete project guide
- Step-by-step setup instructions
- IDS configuration
- Troubleshooting guide
- Incident documentation examples
- Attack simulation procedures

---

# Future Improvements

- SIEM integration
- ELK Stack dashboard
- Email alerting
- Additional Suricata rule sets
- Automated response scripts
- Performance optimization

---

# License

This project is licensed under the MIT License.

---

## Author

Developed as a personal cybersecurity project for learning and demonstrating practical skills in network security monitoring, intrusion detection, and traffic analysis using open-source security tools.