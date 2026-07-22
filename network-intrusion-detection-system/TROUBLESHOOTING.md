# Troubleshooting Guide

This guide provides solutions to common issues that may occur while setting up and testing the **Network Intrusion Detection System (IDS)** using Suricata.

---

# Quick Checklist

Before troubleshooting, verify that:

- Both virtual machines are powered on.
- Both VMs are connected to the same Internal Network.
- Network interfaces are configured correctly.
- Commands requiring administrator privileges are executed using `sudo`.
- Suricata is installed successfully.
- Both VMs can communicate using `ping`.

---

# Table of Contents

- Virtual Machine Issues
- Network Configuration
- Ubuntu Server
- Kali Linux
- Suricata
- Log Monitoring
- Attack Simulation
- Performance Issues
- Diagnostic Commands

---

# Virtual Machine Issues

## VirtualBox won't start

### Possible Causes

- Hardware virtualization disabled
- Hyper-V enabled
- Insufficient RAM

### Solution

Enable virtualization (VT-x / AMD-V) in BIOS.

Disable Hyper-V (Windows):

```cmd
bcdedit /set hypervisorlaunchtype off
```

Restart your computer.

---

## Cannot import Kali VM

- Verify the downloaded OVA file.
- Download it again if corrupted.
- Allocate sufficient RAM.
- Ensure VirtualBox is updated.

---

## VM is very slow

Increase allocated resources:

- Kali Linux: 4–6 GB RAM
- Ubuntu Server: 2–4 GB RAM
- 2 CPU cores or more

Enable Hardware Acceleration inside VirtualBox.

---

# Network Configuration

## VMs cannot ping each other

Check that both machines are connected to the same Internal Network.

Verify IP addresses:

```bash
ip addr show
```

Restart networking:

Kali:

```bash
sudo systemctl restart networking
```

Ubuntu:

```bash
sudo netplan apply
sudo systemctl restart systemd-networkd
```

---

## Internet not working on Kali

Use two adapters:

- Adapter 1 → NAT
- Adapter 2 → Internal Network

Verify interfaces:

```bash
ip link show
```

---

# Ubuntu Server

## SSH service not found

Install OpenSSH:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Start service:

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

Check status:

```bash
sudo systemctl status ssh
```

---

## Netplan configuration errors

Validate configuration:

```bash
sudo netplan try
```

Apply:

```bash
sudo netplan apply
```

---

# Kali Linux

## Interface names differ

Instead of:

```
eth0
```

You may have:

```
enp0s3
enp0s8
```

Find interfaces:

```bash
ip link show
```

Use the detected interface names throughout the project.

---

## DNS problems

Add Google DNS:

```bash
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

Restart NetworkManager:

```bash
sudo systemctl restart NetworkManager
```

---

# Suricata

## Installation failed

Update repositories:

```bash
sudo apt update
sudo apt upgrade
```

Install:

```bash
sudo apt install suricata
```

---

## Configuration test fails

Run:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Common causes:

- Incorrect interface
- Invalid YAML syntax
- Missing rules
- Incorrect HOME_NET value

---

## Update rules

```bash
sudo suricata-update
```

---

# Log Monitoring

## No alerts generated

Check service:

```bash
sudo systemctl status suricata
```

Monitor logs:

```bash
sudo tail -f /var/log/suricata/fast.log
```

Generate traffic:

```bash
ping 192.168.100.20
```

---

## Verify monitoring

Monitor JSON events:

```bash
sudo tail -f /var/log/suricata/eve.json
```

---

# Attack Simulation

## Hydra missing

Install:

```bash
sudo apt install hydra
```

---

## Nmap missing

Install:

```bash
sudo apt install nmap
```

---

## SSH brute-force rule not triggering

- Verify SSH is running.
- Lower detection threshold.
- Restart Suricata after editing rules.

---

## Port scan not detected

Try a more aggressive scan:

```bash
nmap -sS -p 1-100 192.168.100.20
```

---

# Performance Issues

## High CPU usage

Reduce enabled logging.

Limit unnecessary rule sets.

Allocate additional RAM.

---

## Slow Virtual Machines

- Close unused applications.
- Increase RAM.
- Enable Nested Paging.
- Store VMs on SSD if possible.

---

# Useful Diagnostic Commands

Network:

```bash
ip addr show
ip route
ping 192.168.100.20
ss -tuln
```

Suricata:

```bash
sudo suricata -T
sudo systemctl status suricata
sudo journalctl -u suricata
```

Logs:

```bash
ls -la /var/log/suricata/
sudo tail -f /var/log/suricata/fast.log
sudo tail -f /var/log/suricata/eve.json
```

System:

```bash
free -h
df -h
top
```

---

# Best Practices

- Keep both VMs on the same Internal Network.
- Verify interface names before configuration.
- Restart services after changing configuration files.
- Test connectivity frequently.
- Save backups of configuration files before editing.

---

# Additional Resources

- Suricata Documentation: https://docs.suricata.io/
- Wireshark Documentation: https://www.wireshark.org/docs/
- Kali Linux Documentation: https://www.kali.org/docs/
- Ubuntu Server Documentation: https://ubuntu.com/server/docs

---

# License

This project is licensed under the MIT License.