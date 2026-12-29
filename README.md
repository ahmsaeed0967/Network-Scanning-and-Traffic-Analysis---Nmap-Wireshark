# Network Scanning and Traffic Analysis (Nmap + Wireshark)

A lab project where we scanned a deliberately vulnerable machine with Nmap and watched the same traffic in Wireshark. Made for the course CY2004 at FAST-NUCES Islamabad.

![Nmap service and version scan of the lab target](docs/version-scan.png)

**Full report:** [Cyber_Project_Document.pdf](Cyber_Project_Document.pdf) (28 pages)

[Watch the short walkthrough video](https://cdn.jsdelivr.net/gh/ahmsaeed0967/Network-Scanning-and-Traffic-Analysis---Nmap-Wireshark@main/docs/demo.mp4) (66 seconds, no sound, made from the screenshots in our report)

## Lab setup

| Machine | Role |
|---|---|
| Kali Linux | Scanning and packet capture |
| Metasploitable 2 | Target, made insecure on purpose for learning |

Both ran as virtual machines in UTM on a private network.

## What we did

| Step | Command |
|---|---|
| Find live hosts | `nmap -sn <network>/24` |
| Scan all TCP ports | `nmap -p- <target> -T4` |
| Find service versions | `nmap -sV <target>` |
| Detect the operating system | `nmap -O <target>` |
| Run NSE scripts | `http-title`, `ftp-anon`, `smb-os-discovery` |

While the scans ran, we used Wireshark filters to see what each one looks like on the network:

```
arp
icmp
udp
tcp.flags.syn==1 && tcp.flags.ack==0
```

![SYN packets from the scan in Wireshark](docs/wireshark-syn.png)

## Main findings

- 23 open TCP ports in the default version scan, including FTP, SSH, Telnet, HTTP, SMB, MySQL and VNC
- vsftpd 2.3.4, a version known for a backdoor
- Telnet, which sends passwords in plain text
- Old versions of Apache, Samba and MySQL

The report explains how an attacker could use these. We identified the weaknesses but this repo has no exploit code.

## How to fix them

- Turn off services that are not needed, and replace Telnet with SSH
- Update old software
- Use a firewall and network segmentation
- Remove anonymous access and use strong passwords, with Fail2ban for SSH and FTP

## Team

Waleed Ahmadzai and Ahmed Saeed

## Note

Everything was done in our own lab. Only scan systems that you own or have permission to test.
