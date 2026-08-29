Network Security & Scanning

Task 2 — Port & Service Scanning

This project demonstrates practical network port and service scanning using Nmap in an authorized local Kali Linux testing environment.

Objective

The objective of this task was to:

* Perform TCP port scanning
* Perform UDP port scanning
* Identify open and closed ports
* Detect running network services
* Perform service and version detection
* Attempt operating system detection
* Document and analyze the scan results

Testing Environment

Component	Details
Operating System	Kali Linux
Scanning Tool	Nmap 7.99
Target	Localhost (127.0.0.1)
Test Service	Python HTTP Server
Test Port	8080/TCP
Python Version	3.14.6

Methodology

A temporary Python HTTP server was created on TCP port 8080 to provide a controlled service for the Nmap assessment.

python3 -m http.server 8080

The following Nmap scans were performed.

1. TCP SYN Scan

sudo nmap -sS 127.0.0.1

The -sS option was used to perform TCP SYN scanning and identify accessible TCP ports.

2. Service & Version Detection

sudo nmap -sS -sV -p 8080 127.0.0.1

The -sV option was used to identify the service and version running on the open port.

3. OS Detection

sudo nmap -O 127.0.0.1

The -O option was used to attempt operating-system fingerprinting.

4. UDP Scan

sudo nmap -sU --top-ports 20 127.0.0.1

The -sU option was used to scan commonly used UDP ports.

Key Findings

The service detection scan identified the following service:

Port	Protocol	State	Service	Detected Version
8080	TCP	Open	HTTP	SimpleHTTPServer 0.6 (Python 3.14.6)

Nmap successfully detected the HTTP service running on TCP port 8080.

The initial scan of the default 1,000 TCP ports showed the ports as closed before the temporary HTTP server was started. After starting the server, TCP port 8080 was identified as open.

OS Detection Result

Nmap attempted to determine the operating system of the localhost environment. However, multiple fingerprints matched the host, so Nmap could not confidently determine a specific operating system.

This demonstrates an important limitation of OS fingerprinting when performed against a local host environment.

UDP Scan Result

A UDP scan was performed against the top 20 commonly used UDP ports. No significant open UDP service was identified during the test.

Security Observations

The open TCP port 8080 was intentionally created for testing purposes.

In a production environment:

* Unnecessary open ports should be closed.
* Exposed services should be properly secured.
* Service versions should be monitored and kept up to date.
* Network access should be restricted using appropriate firewall rules.
* Further vulnerability assessment should be performed on exposed services.

An open port alone does not indicate that a service is vulnerable. Additional vulnerability assessment is required to determine whether security weaknesses exist.

Evidence

The repository contains:

* Nmap scan outputs
* Screenshots of the scanning process
* Detailed Nmap scan report

Ethical Considerations

All scanning activities were performed against the local Kali Linux environment (127.0.0.1) under the user’s control.

No unauthorized external systems or public websites were targeted.

Tools Used

* Kali Linux
* Nmap 7.99
* Python 3.14.6 HTTP Server

Conclusion

This task provided practical experience with network reconnaissance and port/service enumeration using Nmap.

TCP SYN scanning, service and version detection, OS fingerprinting, and UDP scanning were successfully performed against an authorized local test environment.

The exercise demonstrated how security professionals can identify exposed ports and determine the services running on a system, providing an important foundation for subsequent vulnerability assessment and network security analysis.
