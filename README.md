# Kioptrix Level 1 Writeup

This repository documents the penetration testing process and analysis of the **Kioptrix Level 1** virtual machine. This challenge serves as an excellent introduction to vulnerability assessment, exploitation, and privilege escalation in Linux environments.

## Table of Contents
1. [Reconnaissance](#reconnaissance)
2. [Vulnerability Assessment](#vulnerability-assessment)
3. [Exploitation](#exploitation)
4. [Privilege Escalation](#privilege-escalation)
5. [Conclusion](#conclusion)

## Reconnaissance
Initial enumeration was performed to identify the target and its exposed services.
- **Tools:** `nmap`, `netdiscover`
- **Findings:** The target machine exposes ports 22 (SSH), 80/443 (HTTP/HTTPS), 111 (RPC), and 139 (Samba).

## Vulnerability Assessment
Based on service version enumeration:
- **Samba:** Identified an outdated version vulnerable to `trans2open` (CVE-2003-0201).
- **Apache:** Identified `mod_ssl` 2.8.4, which is vulnerable to the "OpenFuck" exploit (CVE-2002-0656).

## Exploitation
I demonstrated two distinct attack vectors:
1. **Remote Code Execution (RCE) via Samba:** Using Metasploit to exploit the buffer overflow in the Samba service to gain a root shell directly.
2. **RCE via Apache SSL:** Exploiting the `mod_ssl` vulnerability to gain a shell as the `apache` user.



## Privilege Escalation
After gaining low-privilege access as the `apache` user, I performed local privilege escalation:
- **Method:** Utilized a `ptrace/kmod` race condition vulnerability (CVE-2003-0127) within the Linux kernel.
- **Process:** Compiled and executed the exploit on the target to transition from `apache` to `root` privileges.

## Conclusion
This challenge highlighted the critical importance of keeping legacy software patched and the dangers of buffer overflow vulnerabilities. It also provided hands-on experience in the transition from initial access to full system compromise.

*Disclaimer: This write-up is for educational and ethical testing purposes only.*
