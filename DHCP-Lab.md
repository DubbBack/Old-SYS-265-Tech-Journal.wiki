### 1) Enable DHCP Server per interface
pfSense GUI:  
Services → DHCP Server  
Choose the interface LAN  
Check Enable DHCP server  
Set pool range (.150-.175)  

### 2) Set DHCP options
Gateway: 10.0.5.2  
DNS servers: 10.0.5.5
Domain name: colin.local

Log into WKS01 as your named domain admin.  
Open an elevated PowerShell (Run as Administrator).
```
whoami
ipconfig /all
```
Deliverable 1: Log into wks01 as your named domain admin and configure the Network Adapter such that the IP address and DNS server are retrieved automatically from your new DHCP server.
<img width="664" height="527" alt="image" src="https://github.com/user-attachments/assets/cf124f11-e803-4845-830f-4db683b7d6ae" />  





Deliverable 2: You want to display some relevant data elements, the way you want to (instead of default screen outputs). Create a focused Powershell script “dhcp_check.ps1” (with relevant code comments) which provides at least the relevant data elements below: 
- Named Domain User
- IPv4 Address 
- DHCP Server’s IP 
- Gateway’s IP 
- DNS’s IP

