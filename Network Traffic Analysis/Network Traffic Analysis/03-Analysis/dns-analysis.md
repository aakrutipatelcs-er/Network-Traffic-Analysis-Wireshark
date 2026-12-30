# DNS Query and Response Analysis

## Objective
Observe DNS queries and responses and identify the requested record types.

## Capture details
- File: `dns-query-capture.pcap`
- Total packets: 42
- UDP packets: 6
- DNS query/response pairs: 3
- Capture duration: approximately 5.997 seconds

## Verified DNS activity
The capture contains three query/response pairs:
- PTR query and response.
- A query and response for `example.com`.
- AAAA query and response for `example.com`.

The A response contains two answer records; the AAAA response contains one answer record. The PTR response contains one answer record.

## DNS record types
- **A:** maps a hostname to an IPv4 address.
- **AAAA:** maps a hostname to an IPv6 address.
- **PTR:** supports reverse DNS lookup, mapping an address to a name.

## Wireshark filters
```wireshark
dns
dns.flags.response == 0
dns.flags.response == 1
dns.qry.type == 1
dns.qry.type == 28
dns.qry.type == 12
udp.port == 53
```

## Conclusion
The capture demonstrates DNS request/response behaviour and three record types: PTR, A and AAAA. DNS names and responses can reveal browsing or application activity, so review and redact sensitive names before publishing packet captures.
