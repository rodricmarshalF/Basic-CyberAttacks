# 🚀 DDoS Traffic Analysis using hping3 & Wireshark

![Linux](https://img.shields.io/badge/Linux-Kali-blue?logo=linux)
![Wireshark](https://img.shields.io/badge/Wireshark-Network%20Analysis-blue)
![hping3](https://img.shields.io/badge/hping3-Packet%20Crafting-red)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Network%20Security-success)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📖 Overview

This project demonstrates the practical implementation and analysis of various **Denial-of-Service (DoS)** and **Distributed Denial-of-Service (DDoS)** flood attacks in a controlled laboratory environment using **Kali Linux**, **hping3**, and **Wireshark**.

The primary objective of this project is to understand how different flooding attacks affect network services, how they appear during packet capture, and how defenders can detect and mitigate these attacks.

Unlike many beginner projects that simply execute attack commands, this repository focuses on understanding the networking concepts behind each attack, analyzing packet-level behavior, and explaining defensive mechanisms used in modern enterprise networks.

> **Educational Purpose Only**
>
> All attacks demonstrated in this repository were performed in an isolated virtual laboratory. These techniques should only be used on systems that you own or have explicit authorization to test.

---

# 🎯 Objectives

The main objectives of this laboratory are:

- Understand the difference between DoS and DDoS attacks.
- Learn how network flooding attacks affect servers.
- Perform controlled packet flooding using hping3.
- Capture network traffic using Wireshark.
- Analyze packet behavior during attacks.
- Understand how TCP, UDP, and ICMP protocols behave during abnormal traffic conditions.
- Learn common detection techniques.
- Study mitigation strategies used by enterprise networks.
- Improve practical knowledge of network security and penetration testing.

---

# 🧰 Tools Used

| Tool | Purpose |
|------|----------|
| Kali Linux | Attack machine |
| Ubuntu/Linux VM | Victim machine |
| hping3 | Packet generation and flood simulation |
| Wireshark | Packet capture and protocol analysis |
| VMware Workstation | Virtualization platform |
| Terminal | Command execution |

---

# 🖥️ Lab Environment

The experiments were conducted inside an isolated virtual environment to ensure that no production systems or public networks were affected.

## Attacker Machine

- Kali Linux
- hping3
- Root privileges
- Terminal

## Victim Machine

- Ubuntu Linux Virtual Machine
- SSH enabled
- Apache Server (for HTTP testing)
- Network monitoring enabled

## Network Configuration

- VMware NAT Network
- Internal Virtual Network
- Internet Isolation
- Packet Capture using Wireshark

---

# 🌐 Network Topology

```
                   +--------------------+
                   |    Kali Linux      |
                   |  (Attacker System) |
                   +---------+----------+
                             |
                             |
                      VMware NAT Network
                             |
        --------------------------------------------
                             |
                   +---------+----------+
                   |     Ubuntu VM      |
                   |   (Victim Server)  |
                   +---------+----------+
                             |
                             |
                      Wireshark Capture
```

---

# 📚 Background

Network services communicate using protocols such as **TCP**, **UDP**, and **ICMP**.

These protocols allow computers to exchange information reliably across local and global networks.

A Denial-of-Service attack attempts to interrupt this communication by overwhelming the target with more requests than it can process.

Instead of exploiting software vulnerabilities, flood attacks exploit the limited computational resources available on a server.

These resources include:

- CPU
- Memory
- Network Bandwidth
- Connection Tables
- Socket Buffers
- Application Threads

Once these resources become exhausted, legitimate users experience:

- Slow response times
- Connection failures
- Service interruptions
- Complete service outage

---

# 🔍 What is a Denial-of-Service (DoS) Attack?

A **Denial-of-Service (DoS)** attack is a cyberattack designed to make a computer system, application, or network service unavailable to legitimate users.

Unlike attacks that focus on stealing confidential information, DoS attacks focus on disrupting the availability of services.

A traditional DoS attack is usually launched from a **single attacking machine**.

The attacker continuously sends packets or requests toward the target until one or more system resources become exhausted.

Common resources targeted include:

- CPU utilization
- Memory allocation
- Network bandwidth
- File descriptors
- TCP connection tables
- Application worker threads

Once these resources are exhausted, the server becomes unable to process legitimate user requests.

---

# 🌍 What is a Distributed Denial-of-Service (DDoS) Attack?

A Distributed Denial-of-Service (DDoS) attack follows the same objective as a DoS attack but differs significantly in execution.

Instead of relying on a single attacking machine, a DDoS attack uses hundreds, thousands, or even millions of compromised devices called a **botnet**.

These compromised systems simultaneously send malicious traffic toward the target.

Since the traffic originates from many geographically distributed systems, blocking individual IP addresses becomes ineffective.

Large-scale DDoS attacks can generate traffic measured in:

- Gigabits per second (Gbps)
- Terabits per second (Tbps)
- Millions of packets per second (Mpps)

Modern DDoS attacks often target:

- Web servers
- DNS servers
- Cloud infrastructure
- Gaming servers
- Financial institutions
- Government services

---

# 📊 DoS vs DDoS

| Feature | DoS | DDoS |
|----------|-----|------|
| Number of Attackers | One | Thousands or Millions |
| Traffic Source | Single IP | Multiple IP Addresses |
| Difficulty of Detection | Easy | Difficult |
| Traffic Volume | Moderate | Extremely High |
| Blocking Method | Block Single IP | Advanced Filtering Required |
| Common Source | One Computer | Botnet |
| Impact | Medium | Severe |

---

# 🧠 Why Study Flood Attacks?

Understanding flood attacks helps cybersecurity professionals:

- Identify abnormal network traffic.
- Detect early indicators of compromise.
- Analyze packet captures.
- Configure intrusion detection systems.
- Develop firewall rules.
- Design secure network architectures.
- Build effective DDoS mitigation strategies.

For penetration testers, understanding these attacks is important because many organizations evaluate the resilience of their infrastructure against denial-of-service scenarios during security assessments.
