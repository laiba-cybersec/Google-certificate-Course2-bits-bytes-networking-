## Chart Summary

```mermaid
flowchart TD
    START["Course 2: The Bits and Bytes of Computer Networking<br/>MIS & Networking Fundamentals"] --> M1

    subgraph M1["Module 1: Networking Basics"]
        M1A["Physical & Data Link<br/>Cables, Duplex, MAC, CRC · 100%"]
        M1B["5-Layer / OSI Mapping<br/>Switch vs. Router · 100%"]
        M1C["Module 1 Challenge<br/>CSMA/CD & TCP/IP · 90%"]
        M1A --> M1B --> M1C
    end

    M1 --> M2["Module 2: The Network Layer<br/>IPv4/IPv6, Subnetting, Routing, NAT"]
    M2 --> M3["Module 3: Transport & Application Layers<br/>TCP vs. UDP, Ports, DNS, DHCP, HTTP/HTTPS"]
    M3 --> M4["Module 4: Networking Services<br/>Directory Services, VPNs, Proxies, Cloud Basics"]
    M4 --> M5["Module 5: Connecting to the Internet<br/>WAN, Modems, Fiber, Wireless & Troubleshooting"]
    M5 --> M6["Module 6: Troubleshooting & Future of Networking<br/>Connectivity Checks · 85%"]
    M6 --> OUT["MIS & GRC Portfolio Outcome<br/>Resilient Infrastructure & Audit Readiness"]
```

    
