# Man-in-the-Middle (MITM) Attack using ARP Poisoning

## Overview

This project demonstrates a **Man-in-the-Middle (MITM)** attack using **ARP Poisoning (ARP Spoofing)** in a controlled virtual lab environment. The attack was performed with **Bettercap**, and the intercepted network traffic was analyzed using **Wireshark** to understand how attackers can intercept communication between a victim and a gateway.

> **Disclaimer:** This experiment was conducted only in an isolated lab for educational and ethical cybersecurity purposes.

## What is a MITM Attack?

A **Man-in-the-Middle (MITM)** attack is a cyberattack where an attacker secretly positions themselves between two communicating devices. Instead of data traveling directly between the victim and the gateway, it passes through the attacker's machine, allowing the attacker to intercept, inspect, or modify the traffic.

## What is ARP Poisoning?

**ARP (Address Resolution Protocol)** is used to map an **IP address** to a **MAC address** within a Local Area Network (LAN).

**ARP Poisoning (ARP Spoofing)** is a technique where the attacker sends **fake ARP replies** to both the victim and the gateway, making each device believe that the attacker's MAC address belongs to the other.

As a result:

* The victim sends its traffic to the attacker instead of the gateway.
* The gateway sends its traffic to the attacker instead of the victim.
* The attacker transparently forwards the traffic, allowing communication to continue while monitoring the data.

## Objective

* Understand the working of MITM attacks.
* Learn how ARP Poisoning redirects network traffic.
* Perform ARP Poisoning using Bettercap.
* Capture and analyze packets using Wireshark.

## Tools Used

* Kali Linux
* Bettercap
* Wireshark
* VMware Workstation

## Attack Workflow

1. Identify the victim and gateway IP addresses.
2. Enable ARP Spoofing using Bettercap.
3. Poison the ARP tables of both the victim and the gateway.
4. Intercept the network traffic passing through the attacker.
5. Analyze the captured packets using Wireshark.

## Wireshark Filters

```text
arp
http
tcp
dns
```

## Results

* Successfully demonstrated a MITM attack using ARP Poisoning.
* Intercepted network traffic between the victim and the gateway.
* Captured ARP, TCP, DNS, and HTTP packets in Wireshark.
* Observed how ARP Poisoning enables traffic interception.

## Prevention

* Use HTTPS instead of HTTP.
* Enable Dynamic ARP Inspection (DAI).
* Use static ARP entries in critical networks.
* Monitor for unusual ARP traffic.
* Use VPNs on untrusted networks.

## Learning Outcomes

* Understood the role of ARP in local networks.
* Learned how ARP Poisoning enables MITM attacks.
* Gained hands-on experience with Bettercap and Wireshark.
* Understood the importance of secure communication and network defenses.
