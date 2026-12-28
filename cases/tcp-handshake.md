# TCP 3-Way Handshake

Tools: tcpdump, Wireshark display filter `tcp`
Environment: Mininet / CyberOps lab, capture file `capture.pcap`

Command used:

```bash
tcpdump -r /home/analyst/capture.pcap tcp -c 3
```

Observed flow between 10.0.0.11 and 172.16.0.40:http: SYN, SYN-ACK, ACK,
with sequence/acknowledgement numbers and TCP options visible in both
tcpdump output and Wireshark (50 packets in capture, 4 displayed by filter).

Takeaway: the handshake proves both directions, negotiated options, and
initial sequence numbers before any HTTP data moves.
