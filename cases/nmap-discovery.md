# Nmap Service Discovery

Tool: Nmap, authorized lab network only
Command used:

```bash
nmap -A -T4 192.168.0.0/24
```

Result: 256 addresses scanned, 1 host up (192.168.0.14) in 193.14s.
Open services found: 21/tcp FTP (vsftpd, anonymous login allowed),
22/tcp SSH (OpenSSH 8.2), 23/tcp Telnet.

Takeaway: anonymous FTP plus Telnet on the same host is a clear hardening
finding: disable anonymous FTP, replace Telnet with SSH, and restrict
management services by ACL/firewall.
