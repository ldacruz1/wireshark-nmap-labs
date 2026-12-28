# DNS over UDP

Tool: Wireshark display filter `dns`
Capture: `dns-traffic.pcap` (380 packets, 28 displayed)

Observed: 192.168.0.11 sent A/AAAA queries for www.google.com to 8.8.8.8
over UDP port 53. The matching response frame was larger (90 bytes) because
it carries answer records. Source/destination IP and UDP ports reverse on
the response; the client source port becomes the response destination port.

Takeaway: DNS troubleshooting starts with query/response pairing, RCODE,
record type, and whether the response actually returned usable answers.
