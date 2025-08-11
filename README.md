# Task5
# Network Traffic Capture & Analysis using Wireshark

## Overview
This repository contains a Wireshark packet capture (.pcap) and a concise report analyzing network traffic. The goal is to identify and document key protocols, highlight interesting packet details, and share findings clearly and reproducibly.

## Steps Executed
1. Installed **Wireshark** on the system.  
2. Began capturing on the active network interface.  
3. Generated traffic by.
4. Captured traffic for about one minute.  
5. Applied protocol filters in Wireshark . 
6. Exported the capture as a `.pcap` file.  
7. Created a summary of findings.

## Protocols Identified
- **DNS** (UDP port 53) – Domain resolution queries and responses  
- **HTTP** (TCP port 80) – Standard web traffic (if captured)  
- **QUIC** – Modern UDP-based encrypted transport used by HTTP/3  
- **TCP** – Connection setup and teardown handshakes.

## Summary of Findings 
- **DNS**: Your device resolved at least one domain to its IP.  
- **QUIC**: Detected UDP QUIC packets—indicative of modern encrypted traffic.  
- **TCP**: Observed the classic three-way handshake (SYN → SYN-ACK → ACK).  
