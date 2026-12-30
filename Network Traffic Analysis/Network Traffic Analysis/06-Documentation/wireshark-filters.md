# Wireshark Display Filter Reference

| Purpose | Display filter |
|---|---|
| All TCP | `tcp` |
| TCP SYN | `tcp.flags.syn == 1` |
| Initial SYN only | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN-ACK | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| TCP reset | `tcp.flags.reset == 1` |
| UDP | `udp` |
| ICMP | `icmp` |
| ICMP Echo Request | `icmp.type == 8` |
| ICMP Echo Reply | `icmp.type == 0` |
| DNS | `dns` |
| DNS queries | `dns.flags.response == 0` |
| DNS responses | `dns.flags.response == 1` |
| HTTP | `http` |
| HTTP requests | `http.request` |
| HTTP responses | `http.response` |
| TLS | `tls` |
| TLS Client Hello | `tls.handshake.type == 1` |
| TLS Server Hello | `tls.handshake.type == 2` |
| IPv4 | `ip` |
| IPv6 | `ipv6` |
| ARP | `arp` |

## Notes
- These are display filters, entered in Wireshark's display-filter bar after capture.
- A display filter hides nonmatching packets from the current view; it does not delete them from the capture.
- `tcp.stream eq N` requires the correct stream number for the capture. Use **Follow → TCP Stream** to inspect a conversation.
