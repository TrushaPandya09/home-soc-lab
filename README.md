# Home SOC Lab Setup Using Kali Linux and Ubuntu

## Overview

This project demonstrates the creation of a cybersecurity homelab using VirtualBox, Kali Linux, and Ubuntu Server. The lab was designed to simulate a basic enterprise environment for practicing network scanning, traffic analysis, firewall configuration, and Linux administration.

## Objectives

* Build a virtual cybersecurity lab environment
* Configure Ubuntu Server and Kali Linux virtual machines
* Establish network connectivity between systems
* Perform network reconnaissance using Nmap
* Analyze network traffic using Wireshark
* Configure and verify firewall rules using UFW
* Document findings and security observations

## Lab Environment

### Host System

* Windows Host Machine

### Virtualization Platform

* Oracle VirtualBox

### Virtual Machines

* Ubuntu Server
* Kali Linux

### Security Tools Used

* Nmap
* Wireshark
* UFW (Uncomplicated Firewall)
* OpenSSH

## Project Activities

### 1. Ubuntu Server Setup

* Installed Ubuntu Server
* Configured networking
* Updated system packages
* Enabled SSH access

### 2. Kali Linux Setup

* Installed Kali Linux
* Verified network connectivity
* Prepared security assessment tools

### 3. Firewall Configuration

Commands used:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install ufw
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
```

### 4. Network Reconnaissance

Performed service and port discovery using Nmap:

```bash
nmap -A <Ubuntu-IP>
```

### 5. Traffic Analysis

Used Wireshark to capture and analyze:

* TCP Traffic
* ICMP Packets
* SSH Communications

## Skills Demonstrated

* Linux Administration
* Network Security
* Firewall Management
* Packet Analysis
* Vulnerability Assessment
* Cybersecurity Documentation
* Virtualization
* SOC Fundamentals

## Screenshots

Screenshots of the following activities are included in the repository:

* Ubuntu Server Setup
* Kali Linux Setup
* Nmap Scan Results
* Wireshark Packet Capture
* UFW Firewall Status
  

## Project Documentation

A detailed report describing the lab setup, methodology, findings, and conclusions is included in:

`SOC HOMELAB REPORT.pdf`

## Key Findings

* Successfully established communication between virtual machines.
* Identified active services using Nmap.
* Captured and analyzed network packets using Wireshark.
* Implemented firewall controls using UFW.
* Demonstrated foundational SOC and network monitoring concepts.

## Conclusion

This project provided hands-on experience with virtualization, Linux administration, network security, and traffic analysis. The homelab serves as a foundation for more advanced SOC, threat hunting, and incident response projects.

---

Author: Trusha Pandya

Aspiring SOC Analyst | Cybersecurity Enthusiast
