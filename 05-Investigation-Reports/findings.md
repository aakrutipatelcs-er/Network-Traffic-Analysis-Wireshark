# Summary of Findings

## Capture inventory

| File | Packets | Verified finding |
|---|---:|---|
| `general-network-traffic-capture.pcap` | 52 | 38 TCP, 14 UDP; 49 IPv6 and 3 IPv4 |
| `tcp-handshake-capture.pcap` | 124 | Complete TCP handshake in packets 43–45 |
| `icmp-ping-capture.pcap` | 98 | Five Echo Requests and five Echo Replies |
| `dns-query-capture.pcap` | 42 | PTR, A and AAAA query/response pairs |
| `http-traffic-capture.pcap` | 61 | GET request and HTTP 200 OK response |
| `https-traffic-capture.pcap` | 264 | TLS 1.2/TLS 1.3, handshake records and encrypted application data |

## Key findings
1. TCP connection establishment was observed through the SYN, SYN-ACK and ACK sequence.
2. ICMP ping testing received five replies for five requests in the captured test.
3. DNS resolution activity included A, AAAA and PTR records.
4. Plain HTTP request and response headers were visible in the HTTP capture.
5. TLS records and encrypted application data were present in the HTTPS capture.
6. The general capture contained both TCP and UDP traffic and both IP versions.

## Scope and limitations
- Captures are short samples from one test environment.
- Packet totals include background traffic.
- A capture can miss packets due to interface selection, timing, buffering or network conditions.
- No malicious activity is established by these captures.
- This report does not claim a comprehensive security assessment of the network.
