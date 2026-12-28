# TFTP over UDP

Tool: Wireshark display filter `tftp`
Observed: Read Request for `my_tftp_data` from 10.0.0.12 to 10.0.0.11,
UDP destination port 69, followed by an Error Code response
(file not found) and an Acknowledgement for Block 1.

Takeaway: UDP has no handshake, so the application protocol itself carries
request, error, and acknowledgement semantics. Reading the opcode matters
more than looking for TCP-style flags.
