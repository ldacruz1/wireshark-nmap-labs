# Wireshark & Nmap Packet Analysis Labs

Hands-on packet-analysis work from Cisco CyberOps / NetAcad labs (TECH 171),
completed in NDG NETLAB and Mininet environments with Wireshark, tcpdump,
and Nmap.

This repository contains my own case notes and conclusions. It does not
redistribute Cisco lab PDFs or screenshots.

## Cases

| Case | Tools | What I verified |
|---|---|---|
| [TCP 3-way handshake](cases/tcp-handshake.md) | tcpdump, Wireshark `tcp` | SYN / SYN-ACK / ACK between 10.0.0.11 and 172.16.0.40:http |
| [Nmap service discovery](cases/nmap-discovery.md) | `nmap -A -T4` | FTP, SSH, and Telnet services on a lab host |
| [DNS over UDP](cases/dns-udp.md) | Wireshark `dns` | A/AAAA queries to 8.8.8.8 and response framing |
| [TFTP over UDP](cases/tftp-udp.md) | Wireshark `tftp` | Read Request, file-not-found error, ACK block 1 |
| [HTTP vs HTTPS/TLS](cases/http-vs-https.md) | Wireshark `http`, `tcp.port==443` | Plaintext form data vs TLS 1.2 encrypted application data |
| [Ethernet & ICMP frames](cases/ethernet-icmp.md) | Wireshark `icmp`, Mininet | Echo request/reply, MAC/IP roles, 0% ping loss |

## Skills demonstrated

- Reading packet captures by protocol filter and frame detail
- Separating Ethernet, IP, TCP/UDP, and application layers
- Using tcpdump to inspect a capture from the terminal
- Authorized lab network scanning and service identification with Nmap
- Explaining why HTTPS protects application data and HTTP does not
