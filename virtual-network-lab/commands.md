# COMMANDS USED IN THIS LAB

## Module-1 Commands:
### 1. *ip addr* -> This command is used to display network interface and IP address on a linux system.
(Used in Kali linux)

### 2. *ifconfig* -> This command is used to display network interface configuration, including IP address.
(Used in Metasploitable)

### 3. *ping* -> Test connectivity between two devices using ICMP echo request.

   **COMMAND USED**
   ```bash
   ping -c 4 <target-ip-address>
   ```
   Here,
      'ping' sends network requests to the target machine,
      '-c 4' used to send exactly 4 requests (data packets). you can change the number from 4 to n.
      'target-ip-address' is the address of machine you wants to ping or the machine which is being tested.

## Module-2 Commands:
### 1. Host Discovery -> Discover host on a network using a range.
   
   **COMMAND USED**
   ```bash
    nmap -sn 10.0.2.0/24
   ```
  Here,
    we are looking for host in a range. you can directly look for a particular host or a target machine   using
    ```bash
    nmap -sn 10.0.2.3
    ```
### 2. Basic Port Scan -> Shows all the Open or closed ports on the target machine.

  **COMMAND USED**
  ```bash
  nmap <target-ip>
  ```
### 3. Service Version -> To detect the version of service or software running on that particular port

**COMMAND USED**
```bash
nmap -sV 10.0.2.3
```
## Module-3 Commands:
### 1. Install Wireshark -> run these commands to download Wireshark if it's not downloaded (usually Wireshark is pre installed in kali-linux)
Type Command:
    ```bash
    sudo apt update
    ```
then:
  ```bash
  sudo apt install wireshark -y
  ```
### 2. Check Version -> Displays the version of Wireshark.
```bash
wireshark --version
```
### 3. Launch Wireshark -> start Wireshark using the command
```bash
wireshark
```
  
  
   
