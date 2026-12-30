# HTTPS and TLS Traffic Analysis

## Objective
Identify TLS protocol activity associated with encrypted web communication.

## Capture details
- File: `https-traffic-capture.pcap`
- Total packets: 264
- TCP packets: 257
- UDP packets: 6
- Capture duration: approximately 8.226 seconds

## Verified observations
The capture contains TLS 1.2 and TLS 1.3 traffic. Packet inspection shows:
- Client Hello records.
- Server Hello records.
- Change Cipher Spec records.
- Application Data records.

The packet-level TLS record inspection identified 64 TLS records: 8 handshake records, 4 Change Cipher Spec records and 52 Application Data records. Wireshark's packet list also shows Client Hello and Server Hello messages.

## Wireshark filters
```wireshark
tls
tls.handshake
tls.handshake.type == 1
tls.handshake.type == 2
tls.record.content_type == 23
tcp.port == 443
```

## Security observation
TLS protects application data in transit. A packet capture can still expose metadata such as IP addresses, ports, timing, TLS versions and sometimes the server name. Encrypted application data is not normally readable without the appropriate session secrets.

## Conclusion
The capture demonstrates TLS 1.2/TLS 1.3 negotiation and encrypted application data. It is evidence of encrypted transport traffic, not proof that every aspect of the connection or endpoint is secure.
