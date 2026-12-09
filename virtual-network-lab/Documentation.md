## 1. Project Overview
This project involves building and expanding a virtual cybersecurity lab using Oracle VirtualBox. The lab provides a practical enforcement for learning network configuration, network discovery, traffic analysis, firewall security and windows even investigation.

## 2. Project Objectives
- Understand virtual machine networking
- Learn network discovery and port scanning using Nmap
- Analyze network traffic using Wireshark
- Configure and test firewall rules
- Investigate windows security events

## 3. Lab Environment
| Components | Details |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization Software | Oracle Virtual Box | 
| VM 1 | Kali Linux |
| VM 2 | Metasploitable2 | 
| Network Type | NAT Network |
| Network Name | Cybersecurity-lab |

## 4. Project Module

### Module 1: Virtual Network Configuration

**OBJECTIVES:** Build a virtual environment where multiple operating system can communicate within a controlled network.

**ACTIVITIES:**
- Configured Kali Linux, Metasploitable2 machines
- Created a shared NAT network named 'cybersecurity-lab'
- Configured Virtual machines to use the same network
- Identified Virtual machines IP
- Tested Connectivity using Ping command

**CONNECTIVITY TESTING:**
- Kali Linux to Metasploitable2 : SUCESSFUL!

**LEARNING OUTCOME**
- Understanding Virtualization
- Basic network configuration
- IP address identification
- Network connectivity testing

**FOR DETAILED DOCUMENTATION OF MODULE 1 VISIT** [Module-1-documentation](Module-1-documentation.md)
  
### Module 2: Network Discovery and Port Scanning Using Nmap

**OBJECTIVES:** Discover devices and identify open ports and services within virtual lab.

**ACTIVITIES:**
- Explore Nmap and its basic functionality
- Perform host discovery
- Identify Open Ports
- Perform basic services identification
- Analyze scan result

**LEARNING OUTCOMES:**
- Network reconnaissance
- Port scanning
- Service identification
- Understanding network exposure

**FOR DETAILED DOCUMENTATION OF MODULE 2 VISIT** [Module-2-documentation](Module-2-documentation.md)

### Module 3: Network Traffic Analysis Using Wireshark

**OBJECTIVES:** Capture and analyze network traffic to understand communication between  devices.

**Activities:**
- Explore the Wireshark interface
- Capture packets within the virtual lab
- Analyze ICMP traffice
- Examine DNS and HTTP packets
- Understand packet headers and protocols

**LEARNING OUTCOMES:**
- Packet capture
- Network protocol analysis
- Traffic investigation
- Basic network troubleshooting

**FOR DETAILED DOCUMENTATION OF MODULE 1 VISIT** [Module-3-documentation](Module-3-documentation.md)

### Module 4: Firewall Configuration and Testing

**OBJECTIVES:** Understand how firewalls control incoming and outgoing network traffic.

**ACTIVITIES:** 
- Explore Windows Defender Firewall
- Understand inbound and outbound rules
- Create and test basic firewall rules
- Observe how firewall rules effect network connectivity

**LEARNING OUTCOMES:**
- Firewall Configuration
- Network Access Controle
- Basic Security Testing
- Understanding Traffic Filtering

### Module 5: Windows Event Log Analysis

**OBJECTIVES:** Explore windows event logs and understand how system activities are recorded.

**ACTIVITIES:**
- Explore Windows Event Viewer
- Examine Windows Security Logs
- Understand Successful and failed login events
- Identify relevant IDs

**LEARNING OUTCOMES**
- Windows log analysis
- Security event investigation
- Authentication monitoring
- Basic incident investigation

## 5. Network Configuration:

**Network Name:** Cybersecurity-lab

**Network Type:** NAT network

Virtual machines are configured to communicate through the shared virtual network.

### Virtual Machine IP Address
| Virtual Machine | IP Address |
|---|---|
| Kali Linux | To Be Documented |
| Metasploitable2 | To Be Documented |

## 6. Security Consideration
- The lab is used for authorized cybersecurity practice.
- Metasploitable2 is intentionally vulnerable.
- Vulnerable machine must remain isolated from public and home network.
- Snapshots are maintained to restore virtual machines when required.

## 7. Conclusion
This project provides a practical environment for developing foundational cybersecurity skills through virtual networking, network reconnaissance, packet analysis, firewall configuration and windows event investigation.
The lab combines theoretical understanding with hands-on practice and technical documentation.

