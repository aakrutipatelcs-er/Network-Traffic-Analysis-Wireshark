# Network Traffic Analysis Using Wireshark

A beginner-friendly network traffic analysis project demonstrating packet capture, protocol identification, and investigation using Wireshark.

## Project objective
Capture and inspect common network communications, understand how protocols behave, apply Wireshark display filters, and document evidence-based findings.

## Tools
- Wireshark
- Windows 11
- Windows Command Prompt (`curl`, `ping`, and `nslookup`)

## Captures analysed

| Capture | Packets | Main observation |
|---|---:|---|
| General network traffic | 52 | 38 TCP and 14 UDP packets |
| TCP handshake | 124 | Complete TCP three-way handshake identified |
| ICMP ping | 98 | 5 Echo Requests and 5 Echo Replies |
| DNS query | 42 | A, AAAA and PTR queries with responses |
| HTTP traffic | 61 | HTTP GET request and HTTP 200 OK response |
| HTTPS/TLS traffic | 264 | TLS 1.2/TLS 1.3 records and encrypted application data |

Packet totals include background traffic captured during each session. See the individual analysis reports for details.

## Repository structure

```text
Network-Traffic-Analysis-Wireshark/
├── README.md
├── 02-PCAP-Files/
│   └── (sanitised PCAP files, if safe to publish)
├── 03-Analysis/
│   ├── protocol-analysis.md
│   ├── tcp-analysis.md
│   ├── icmp-analysis.md
│   ├── dns-analysis.md
│   ├── http-analysis.md
│   └── https-analysis.md
├── 04-Screenshots/
│   └── (sanitised Wireshark screenshots)
├── 05-Investigation-Reports/
│   ├── network-investigation-report.md
│   └── findings.md
└── 06-Documentation/
    └── wireshark-filters.md
```

## Key learning outcomes
- Recognising TCP connection establishment.
- Distinguishing ICMP Echo Requests from Echo Replies.
- Understanding DNS A, AAAA and PTR records.
- Inspecting HTTP request and response headers.
- Identifying TLS handshake records and encrypted application data.
- Applying display filters and documenting packet-level evidence.

## Important limitations
This is a controlled learning exercise based on short packet captures. The captures do not establish malicious activity. Packet counts include background traffic, and packet captures represent only the traffic visible to the capture interface during the recorded period.

## Security and privacy
The original captures may contain public and private IP addresses, MAC addresses, DNS names, TLS Server Name Indication (SNI), and other metadata. Do not publish raw PCAP files or unredacted screenshots until they have been reviewed and sanitised. Never publish credentials, session cookies, authentication tokens, or private browsing information.


