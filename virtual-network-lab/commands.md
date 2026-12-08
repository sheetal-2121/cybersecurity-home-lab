**COMMANDS USED IN THIS LAB**

# NETWORK COMMANDS:
1. *ip addr* -> This command is used to display network interface and IP address on a linux system.
(Used in Kali linux)

2. *ifconfig* -> This command is used to display network interface configuration, including IP address.
(Used in Metasploitable)

3. *ping* -> Test connectivity between two devices using ICMP echo request.

   **COMMAND USED**
   ```bash
   ping -c 4 <target-ip-address>
   ```
   Here,
      'ping' sends network requests to the target machine,
      '-c 4' used to send exactly 4 requests (data packets). you can change the number from 4 to n.
      'target-ip-address' is the address of machine you wants to ping or the machine which is being tested.
   
   
