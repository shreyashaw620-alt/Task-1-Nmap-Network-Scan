# Task 1 - Scan Local Network for Open Ports

## Objective
To scan the local network using Nmap and identify open TCP ports on connected devices.

## Tools Used
- Nmap 7.99
- Windows Command Prompt

## Command Used

nmap -sS 192.168.29.0/24

## Summary of Results

Device: 192.168.29.1
Open Ports:
- 53 (DNS)
- 80 (HTTP)
- 443 (HTTPS)
- 7443 (Oracle HTTPS)
- 8080 (HTTP Proxy)
- 8443 (HTTPS Alternative)

Device: 192.168.29.141
- No open TCP ports found.

Device: 192.168.29.89
Open Ports:
- 135 (MSRPC)
- 139 (NetBIOS)
- 445 (Microsoft-DS)

## Conclusion

This task helped me learn how to scan a local network using Nmap, identify active hosts, discover open ports, and understand basic network reconnaissance.