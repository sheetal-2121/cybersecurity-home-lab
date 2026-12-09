# Module 2 – Network Discovery and Port Scanning using Nmap

## 1. Objective

The objective of this module was to understand network discovery, identify active hosts, scan open ports, and detect running services and their versions using Nmap.

## 2. Tools and Technologies Used

- Kali Linux
- Metasploitable2
- Nmap
- VirtualBox Cybersecurity-Lab NAT Network

## 3. Practical Implementation

### Step 1: Identify the Target IP Address

The IP address of Metasploitable2 was identified using:

`ifconfig`

The identified IP address was used as the target for the scanning exercises.

### Step 2: Verify Network Connectivity

Connectivity between Kali Linux and Metasploitable2 was verified using:

`ping -c 4 <TARGET-IP>`

The command successfully received replies from the target machine.

### Step 3: Network Host Discovery

Nmap was used to discover active hosts on the lab network.

Command:

`nmap -sn <NETWORK-RANGE>`

A direct discovery scan was also performed against the Metasploitable2 IP:

`nmap -sn <TARGET-IP>`

The target host was successfully discovered.

### Step 4: Port Scanning

A basic Nmap scan was performed to identify open and closed ports.

Command:

`nmap <TARGET-IP>`

The scan reported 977 closed ports, along with other port results identified as open.

No filtered ports were reported in the observed results.

### Step 5: Service and Version Detection

Service and version detection was performed using:

`nmap -sV <TARGET-IP>`

This scan displayed service information and version details for the detected services.

### Step 6: Save Scan Results

The scan output was saved in normal text format for later reference.

Command:

`nmap -sV <TARGET-IP> -oN service-scan.txt`

The output was successfully saved as `service-scan.txt`.

## 4. Observations and Results

- Successfully identified the Metasploitable2 target IP.
- Verified connectivity between Kali Linux and the target machine.
- Successfully discovered the target host using Nmap.
- Identified open and closed ports.
- Observed 977 closed ports in the basic scan.
- Performed service and version detection.
- Successfully saved scan results in a text file.

**Note:** Exact service names and version numbers should be taken from the saved `service-scan.txt` output rather than assumed.

## 5. Learning Outcomes

Through this module, I learned:

- The purpose and basic functionality of Nmap.
- How to discover active hosts on a network.
- How to perform basic port scanning.
- The difference between open, closed, and filtered ports.
- How to identify services and software versions.
- How to save scan results for documentation and further analysis.

## 6. Security Significance

Port scanning helps security professionals identify exposed services and understand which services are accessible on a system.

Service and version detection can help identify outdated software that may require further security investigation.

An open port does not automatically indicate a vulnerability. Additional analysis is required to assess the security of a service.

## 7. Conclusion

This module introduced network discovery and port scanning using Nmap. The target machine was successfully discovered, its ports were scanned, service information was identified, and the scan results were saved for future reference.
