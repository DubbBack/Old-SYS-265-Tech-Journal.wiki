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

Install and Test SNMP Client on nmon01:  
ssh into nmon01 with "ssh colin@nmon01-colin"
- Install snmp by entering "sudo yum install net-snmp-utils"

Check if done right by doing snmpwalk:
- snmpwalk -Os -c SYS265 -v2c fwo1-colin system

Install SNMPD (a SNMP Server) on web01:  
ssh into web01 do "ssh colin@web01-colin"
- sudo yum install net-snmp-utils net-snmp
- edit the "sudo vi /etc/snmp/snmpd.conf" file by commenting out anything uncommented and adding these lines
- com2sec myNetwork 10.0.5.0/24 SYS265
- group myROGroup v2c myNetwork
- view all included .1 80
- access myROGroup "" any noauth exact all none none  
Then enable and start the service
- systemctl enable snmpd
- systemctl start snmpd

Enable udp port 161:
- sudo firewall-cmd --permanent --add-port=161/udp
- sudo firewall-cmd --reload

Confirm installed correctly by doing an snmpwalk:
- snmpwalk -Os -c SYS265 -v2c web01-colin system

Install SNMP Sevice on AD01:
- On mgmt01 open server manager
- Click Manage -> Add Servers  
Add ad01-colin  

Install SNMP Service:
- Manage -> Add Roles and Features
- In the Select Features section check the bock for SNMP Service and install it

Install SNMP Tools on MGMT01:
- run Server Manager as THE administrator
- Manage -> Add Roles and Features
- In the Select Features section check the bock for SNMP Service and install SNMP Tools

Enable Remote Management on AD01:
- in Server Manager All Servers right click ad01 and select Windows PowerShell
- Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
- Try Remote Computer Management by again right clicking the AD01 server

SNMP Service Security Properties on AD01:
![Screenshot 2025-01-28 134817](https://github.com/user-attachments/assets/aff957ef-2099-4a33-819d-8d703f214a12)
Restart SNMP Service:  
- Restart-Service -Name snmp

Query AD01 from nmon01:
- snmpwalk -Os -c SYS265 -v2c ad01-colin | wc -l
- snmpwalk -Os -c SYS265 -v2c ad01-colin system

Capturing snmp packets nmon01->web01
- on web01 run "sudo yum install tcpdump"
- on web01 run "sudo tcpdump -i ens192 port 161 -c10 -AAA
- on mgmt01 sshing into nmon01 run "snmpwalk -Os -c SYS265 -v2c web01-colin system