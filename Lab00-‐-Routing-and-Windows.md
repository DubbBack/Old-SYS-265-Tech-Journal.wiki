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

- Admin