# HTTP Traffic Analysis

## Objective
Inspect a plaintext HTTP request and the server's response.

## Capture details
- File: `http-traffic-capture.pcap`
- Total packets: 61
- TCP packets: 48
- Capture duration: approximately 8.690 seconds

## Verified observations
The capture contains:
- An HTTP `GET / HTTP/1.1` request.
- Host header: `neverssl.com`.
- User-Agent header identifying curl.
- An `HTTP/1.1 200 OK` response.
- Response content type: `text/html`.

The request is visible in packet 28 and the response is visible in packet 32 of the uploaded capture.

## Wireshark filters
```wireshark
http
http.request
http.response
http.request.method == "GET"
http.response.code == 200
tcp.port == 80
```

## Security observation
Plain HTTP does not encrypt application-layer content. Request paths, headers and response content may be readable to someone who can observe the traffic.

## Conclusion
The capture provides clear evidence of an HTTP GET request and a successful HTTP 200 OK response. It demonstrates the basic request/response model of HTTP.
