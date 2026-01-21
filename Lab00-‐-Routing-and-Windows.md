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
- Admin Password = DubbBack4Days!
- IP = 10.0.5.5
- Netmask: 255.255.255.0
- Gateway: 10.0.5.2
- Preferred DNS: 10.0.5.2
- Computer Name:  ad01-colin
- Manual Windows Update
