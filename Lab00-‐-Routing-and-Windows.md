## Setting Up Environments:
### FW01: 
- net adapter 1 set to WAN and net adapter 2 is set to LAN  
- Assign Interfaces:  
- Wan -> vtnet0 -> 10.0.17.117/24 -> upstream -> 10.0.17.2  
- Lan -> vtnet1 -> 10.0.5.2/24  
### WKS01:
- Net Adapter = LAN
- Username: champuser
- Password: Ch@mpl@1n!25
- static ip: 10.0.5.100/24
- dns and gateway: 10.0.5.2
- hostname wks01-colin
### pfsense setup for fw01 on wks01
- http://10.0.5.2
- user/pass - admin/pfsense
begin configuring fw01
- Hostname = wks01-colin
- Domain name = colin.local
- Primary DNS = 8.8.8.8
- Admin Password = Ch@mpl@1n!25
### AD01 Setup:
- Net Adapter = LAN
- User = Administraitor
- Pass = DubbBack4Days!
- IP = 10.0.5.5
- Netmask: 255.255.255.0
- Gateway: 10.0.5.2
- Preferred DNS: 10.0.5.2
- Computer Name:  ad01-colin
- Manual Windows Update
Installing AD on Server Core:
- Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
- Install-ADDSForest -DomainName colin.local
### MGMT01 Setup:
- User = Administraitor
- Pass = DubbBack4Days!
- Updates = Manuel
- ip = 10.0.5.10
- subnet = 255.255.255.0
- Gateway = 10.0.5.2
- DNS server = 10.0.5.2
- Hostname = mgmt01-colin
### Create User and Admin Accounts on MGMT01
Basic User
- colin.woodrow@colin.local
- Ch@mpl@1n!25  
Administator
- colin.woodrow-adm@colin.local
- DubbBack4Days!

### Create AAA and PTR records -  

## Deliverables:

Go ahead and join wks01 to the domain as your Named Domain user. Q:What needs to be changed to facilitate these changes? You need to change the primary dns so it points to 10.0.5.5 
Deliverable 1:  Invoke PowerShell on mgmt01 and query the Active Directory for your three Windows computers:
<img width="630" height="514" alt="image" src="https://github.com/user-attachments/assets/981d5f5f-b183-413c-96ec-fcdd79032291" />  
  
Deliverable 2:  Enumerate your two named Domain Users (adjust filter for your name)
<img width="726" height="411" alt="image" src="https://github.com/user-attachments/assets/e2f18bbb-067e-46b6-b239-b742d874f697" />  

Deliverable 3:  Print your DNS Server address and DNS A Records.
<img width="894" height="360" alt="image" src="https://github.com/user-attachments/assets/1cccb7bb-d8e0-4363-8745-56b91995b9e6" />  

Deliverable 4:  Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the PowerShell or the traditional tracert method.  Provide a screenshot. 
<img width="918" height="401" alt="image" src="https://github.com/user-attachments/assets/271655e0-184c-4d40-b111-de812ed465c2" />  

Deliverable 5:  Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and the output PTR records.  Here's what the output should look like:
``` 
Get-DnsServerZone -ComputerName ad01-colin | Where-Object {$_.IsReverseLookupZone} | Select-Object ZoneName
```
```
Get-DnsServerResourceRecord -ZoneName "5.0.10.in-addr.arpa" -ComputerName ad01-colin -RRType PTR
```
<img width="919" height="144" alt="image" src="https://github.com/user-attachments/assets/e490dbba-9f78-456f-9ad9-b2a0f5a3f269" />


