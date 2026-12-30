# Network Traffic Investigation Report

## 1. Executive summary
Six packet captures were reviewed using Wireshark. The exercise covered general traffic, TCP connection establishment, ICMP ping, DNS, HTTP and HTTPS/TLS. The captures provide practical evidence of common network protocol behaviour.

## 2. Scope
The review was limited to the six PCAP files supplied for this project. It was an educational packet-analysis exercise, not a penetration test or full network security audit.

## 3. Method
1. Opened each PCAP in Wireshark.
2. Applied protocol-specific display filters.
3. Inspected packet summaries and relevant protocol fields.
4. Compared request and response packets where applicable.
5. Recorded packet counts and observations supported by the captures.

## 4. Results
- **General traffic:** 52 packets, including 38 TCP and 14 UDP packets; 49 IPv6 and 3 IPv4 packets.
- **TCP:** A complete three-way handshake was identified in packets 43–45.
- **ICMP:** Five Echo Requests and five Echo Replies were identified.
- **DNS:** PTR, A and AAAA query/response pairs were identified.
- **HTTP:** An HTTP GET request and HTTP/1.1 200 OK response were identified.
- **HTTPS/TLS:** TLS 1.2 and TLS 1.3 records, handshake activity and encrypted application data were identified.

## 5. Security considerations
HTTP content is transmitted without TLS encryption. TLS encrypts application data in transit, although metadata may remain observable. DNS queries may disclose domain names. Packet captures and screenshots should therefore be reviewed for sensitive information before public sharing.

## 6. Conclusion
The exercise successfully demonstrated the capture and inspection of six common network traffic categories. The findings are supported by the supplied packet captures and illustrate practical use of Wireshark display filters and protocol dissection.

## 7. Limitations
The captures are brief and include background packets. They cannot establish the security posture of the whole network or prove malicious activity. Results should be interpreted only within the scope of the recorded traffic.
