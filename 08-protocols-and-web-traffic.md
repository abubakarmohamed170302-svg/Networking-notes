# Protocols and Web Traffic

## OSI model

| Layer | Function | Example |
|---|---|---|
| 7 Application | Application communication | HTTP, DNS |
| 6 Presentation | Data representation | Encoding, encryption concepts |
| 5 Session | Session management | Session establishment |
| 4 Transport | End-to-end transport | TCP, UDP |
| 3 Network | Routing between networks | IP |
| 2 Data link | Local network frames | Ethernet, MAC |
| 1 Physical | Transmit bits | Cable, radio |

Real protocols do not always fit neatly into one layer.

## DHCP and ARP

DHCP assigns network configuration automatically (IP, gateway, DNS servers). In IPv4, ARP resolves a locally reachable IP address to a MAC address. If the destination is remote, the host normally resolves the next-hop gateway's MAC, not the distant server's MAC. IPv6 uses Neighbor Discovery instead of ARP.

## TCP and UDP

TCP provides a reliable ordered byte stream. It normally establishes a connection with SYN, SYN-ACK and ACK. UDP sends datagrams without built-in delivery guarantees; applications can add reliability. DNS uses both UDP and TCP, and HTTP/3 uses QUIC over UDP.

## HTTP, HTTPS and DNS TTL

HTTP transfers requests and responses. A GET reads a resource; POST submits data. A 200 response means success, 301 means permanent redirect, 404 means not found, and 5xx indicates a server-side failure. HTTPS protects HTTP traffic with TLS encryption and server authentication.

TTL is the lifetime of a cached DNS record in seconds. A resolver can reuse its result until expiry rather than querying the authoritative server each time.

## What happens when I open a website?

1. The browser resolves the hostname, using cached DNS results if available.
2. The host routes packets toward the destination.
3. A transport connection is established (for example TCP for HTTP/1.1 or HTTP/2).
4. For HTTPS, TLS negotiates protection and verifies the server identity.
5. The browser sends an HTTP request and receives a response.

## Troubleshooting

~~~bash
ip addr
ip route
ip neigh
dig example.com
curl -I https://example.com
ss -lnt
~~~

If DNS works but HTTPS fails, check routing, port 443, certificates and service health. A failed ping alone does not prove a server is down.

Reference: [MDN HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview).
