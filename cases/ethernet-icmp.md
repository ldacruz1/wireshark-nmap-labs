# Ethernet & ICMP Frames

Tools: Wireshark display filter `icmp`, Mininet
Observed: ICMP Echo request/reply between 10.0.0.13 and 172.16.0.40.
Example frame: 98 bytes, Ethernet source 3e:69:f8:6d:95:fc,
destination 36:54:05:a5:ae:ad, ICMP Type 8 Echo request, checksum correct.
Ping result in the lab terminal: 82 transmitted, 82 received, 0% loss.

Takeaway: destination MAC is the next hop on the local link, while
destination IP is the final host. That distinction explains why the MAC
can stay the gateway while the IP changes.
