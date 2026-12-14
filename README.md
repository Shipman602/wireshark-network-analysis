# Network Traffic Analysis and Reconnaissance

## Project Overview

This project demonstrates foundational network traffic analysis and reconnaissance using Wireshark and Nmap within a controlled virtualized laboratory environment.

**Completed:** December 2026  
**Project Type:** Academic Cybersecurity Lab

## Technical Environment

| Component | Configuration |
|---|---|
| Analysis System | Kali Linux |
| Target System | Windows 10 |
| Packet Analyzer | Wireshark |
| Network Scanner | Nmap |
| Capture Interface | eth0 |

## Objectives

- Capture and analyze network traffic.
- Identify IPv4 network endpoints.
- Apply protocol-specific display filters.
- Conduct authorized network reconnaissance.
- Interpret network communication and filtering behavior.
- Preserve packet capture evidence.

## Methodology

### 1. Network Traffic Capture

Captured unfiltered network traffic through the Kali Linux eth0 interface, including DHCPv6 traffic.

### 2. Endpoint Identification

Used Wireshark IPv4 endpoint statistics to identify communicating devices within the laboratory environment.

### 3. ICMP Analysis

Applied the `icmp` display filter to examine echo requests transmitted from Kali Linux to Windows 10. No corresponding echo replies were observed.

### 4. Network Reconnaissance

Conducted an authorized Nmap service scan against the Windows 10 virtual machine.

The scan identified 1,000 filtered TCP ports. These results did not establish whether the ports were open or closed.

### 5. TCP Analysis

Applied the `tcp` display filter to isolate TCP traffic, including probes directed toward ports 135 and 445.

### 6. ARP Analysis

Applied the `arp` display filter to examine local network address resolution requests and replies.

### 7. Packet Capture Preservation

Saved and successfully reopened a packet capture containing 2,782 packets.

## Key Findings

- Network reconnaissance activity remained observable despite the absence of responses from the target system.
- Protocol-specific filtering improved visibility into network communication.
- Filtered ports could not be conclusively classified as open or closed.
- Packet timestamps can support incident timeline reconstruction.
- Network reconnaissance alone does not establish malicious intent.

## Skills Demonstrated

- Network traffic analysis
- Wireshark display filtering
- Network reconnaissance
- TCP/IP protocol analysis
- Network endpoint identification
- Packet capture preservation
- Technical documentation
- Security event interpretation

## Ethical Considerations

All activities were conducted within an authorized educational laboratory environment. No unauthorized systems were targeted.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html/)
