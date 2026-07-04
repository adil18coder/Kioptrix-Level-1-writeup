# Reconnaissance & Enumeration

This document details the information gathering phase of the Kioptrix Level 1 assessment.

## 1. Network Discovery
The target machine was identified on the local network using `netdiscover`:

```bash
sudo netdiscover -r 192.168.x.x/24
Target IP: 192.168.x.x

2. Port Scanning
An intensive Nmap scan was performed to identify open ports and service versions.

Bash
nmap -sC -sV -p- -T4 192.168.x.x

3. Enumeration Findings
Samba: The nbstat result indicates the NetBIOS name is KIOPTRIX. No specific Samba version was returned, suggesting an older, potentially vulnerable implementation.

Web Server: Both port 80 and 443 run a legacy Apache/mod_ssl configuration. SSLv2 support is enabled, which is a significant security weakness.

RPC: Port 111/1024 (RPCbind) was identified, but it is less relevant for the primary exploitation path of this machine.

4. Initial Attack Surface
Based on the enumeration, the primary attack vectors are:

Samba: High probability of trans2open buffer overflow.

mod_ssl: Highly vulnerable to the classic OpenFuck exploit.
