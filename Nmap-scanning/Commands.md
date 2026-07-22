# Nmap Commands

## Host Discovery
- nmap <ip>
- nmap -sn <subnet>
- nmap -Pn <ip>

## Port Scanning
- nmap -p 80,443 <ip>
- nmap -p 1-1000 <ip>
- nmap -p- <ip>

## TCP Scan Types
- -sS : SYN Scan
- -sT : TCP Connect Scan
- -sF : FIN Scan
- -sN : NULL Scan
- -sX : Xmas Scan
