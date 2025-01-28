Set up web01:
- ip: 10.0.5.200
- Gateway: 10.0.5.2
- DNS servers 10.0.5.5
- Search Domains: colin.local
- Hostname: web01-colin  
On mgmt01-colin create A and PTR record
    
Create user called colin and add to the wheel group
- adduser colin
- passwd colin
- usermod -aG wheel colin
  
Disable root ssh:
- sudo vi /etc/ssh/sshd_config
- change "PermitRootLogin" to no

Configure fw01's SNMP Service:
- on wks01 go to the web page https://10.0.5.2 and log in to pfsense with credentials admin/pfsense  
Configure SNMP
- three lined drop down menu Services -> SNMP  
configure like below 
![Screenshot 2025-01-28 131156](https://github.com/user-attachments/assets/aadfaf95-9227-43df-a800-8d3239d5a921)
click round arrow to restart service  
![Screenshot 2025-01-28 131528](https://github.com/user-attachments/assets/dbf7cfa5-54dc-4400-b0f2-49eeea0b4899)

Configure nmon01:
- Ip: 10.0.5.11/24
- Gateway: 10.0.5.2
- DNS: 10.0.5.5
- Search domains: colin.local
- Hostname: nmon01-colin  
On mgmt01-colin create A and PTR record  

Create user called colin and add to the wheel group
- adduser colin
- passwd colin
- usermod -aG wheel colin  
Disable root ssh:
- sudo vi /etc/ssh/sshd_config
- change "PermitRootLogin" to no