# HTTP vs HTTPS/TLS

Tools: Wireshark display filters `http` and `tcp.port==443`

HTTP capture: form data was readable as HTML Form URL Encoded plaintext.
HTTPS capture: TLS 1.2 Server Hello, Certificate, Client Key Exchange,
Change Cipher Spec, then Encrypted Application Data. The HTTP section is
replaced by the TLS record layer; payload content is not readable.

Takeaway: HTTPS protects confidentiality and integrity of application data.
It does not by itself prove a site is trustworthy; certificate identity and
site behavior still matter.
