# Protocol Analysis

## Objective
Review the protocol mix in the general network capture and identify the main traffic types.

## Capture details
- File: `general-network-traffic-capture.pcap`
- Total packets: 52
- Capture duration: approximately 1.359 seconds
- TCP packets: 38
- UDP packets: 14
- IPv6 packets: 49
- IPv4 packets: 3

## Observations
1. TCP represents 38 of the 52 captured packets.
2. UDP represents the remaining 14 packets.
3. Most captured IP packets use IPv6 (49), while 3 use IPv4.
4. DNS traffic is present over UDP port 53.
5. TCP traffic on port 443 and UDP traffic on port 443 are present. Port 443/UDP alone does not prove that a packet is QUIC; protocol dissection is needed before making that claim.

## Useful Wireshark filters
```wireshark
tcp
udp
dns
ipv6
ip
tcp.port == 443
udp.port == 443
```

## Conclusion
The capture provides a short sample of mixed TCP/UDP network activity and shows both IPv4 and IPv6. It is useful for basic protocol distribution and traffic inspection. It is too short to represent all network activity or establish malicious behaviour.
