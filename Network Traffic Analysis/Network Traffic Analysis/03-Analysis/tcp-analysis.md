# TCP Three-Way Handshake Analysis

## Objective
Identify the TCP connection-establishment sequence in the capture.

## Capture details
- File: `tcp-handshake-capture.pcap`
- Total packets: 124
- TCP packets: 82
- UDP packets: 38
- Capture duration: approximately 10.125 seconds

## Verified handshake
A complete handshake was identified in packets 43, 44 and 45:

| Packet | Direction | Flags | Interpretation |
|---:|---|---|---|
| 43 | Client to server | SYN | Client requests a TCP connection |
| 44 | Server to client | SYN, ACK | Server acknowledges and agrees to establish the connection |
| 45 | Client to server | ACK | Client acknowledges the server's response |

The three packets belong to the same TCP flow, using client source port 54741 and server destination port 80.

## Wireshark filters
```wireshark
tcp
tcp.flags.syn == 1
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.syn == 1 && tcp.flags.ack == 1
tcp.flags.ack == 1 && tcp.flags.syn == 0
tcp.stream eq 0
```
The stream number can differ on another capture. Use **Follow → TCP Stream** or inspect the matching addresses and ports to confirm the same connection.

## Conclusion
The capture contains packet-level evidence of the TCP three-way handshake: SYN, SYN-ACK and ACK. This demonstrates how TCP establishes a connection before application data is exchanged.
