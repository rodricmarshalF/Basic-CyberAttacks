# Nmap Network Scanning Lab

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Kali_Linux-success)

## Overview
This repository documents practical Nmap reconnaissance performed in a controlled laboratory environment for educational purposes.

## Objectives
- Discover live hosts
- Identify open ports
- Understand TCP scan types
- Practice ethical reconnaissance

## Lab Environment
- Kali Linux
- VMware
- Nmap
- Private lab network

## Basic Host Discovery
```bash
nmap 192.168.1.1
nmap -sn 192.168.1.0/24
nmap -Pn 192.168.1.1
```

## Port Scanning
```bash
nmap -p 80,443 192.168.1.1
nmap -p 1-1000 192.168.1.1
nmap -p- 192.168.1.1
```

## TCP Scan Types
```bash
nmap -sS 192.168.1.1
nmap -sT 192.168.1.1
nmap -sF 192.168.1.1
nmap -sN 192.168.1.1
nmap -sX 192.168.1.1
```

## Key Learnings
- Host discovery techniques
- Port enumeration
- Differences between TCP scan methods
- Ethical usage of reconnaissance tools

## Defensive Perspective
- Monitor scans with IDS/IPS.
- Filter unnecessary ports.
- Enable logging.
- Keep services patched.

## Disclaimer
All testing was performed in an isolated lab environment for educational purposes only.
