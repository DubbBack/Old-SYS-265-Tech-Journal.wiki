Setting Up Environments
- Setting up fw01
- net adapter 1 set to WAN and net adapter 2 is set to LAN
- Assign Interfaces
- Wan -> em0 -> 10.0.17.125/24 -> upstream -> 10.0.17.2 
- Lan -> em1 -> 10.0.5.2/24

Setting up wks01
- Net Adapter = LAN 
- Username: Colin Woodrow
- static ip: 10.0.5.100/24
- dns: 10.0.5.2
- hostname wks01-colin

FW wizard
- Navigate to https://10.0.5.2 and login using admin/pfsense
- #Follow the FW wizard and make the following changes:
- hostname:fw01-yourfirstname
- Domain: yourfirstname.local
- Primary DNS Server 8.8.8.8
- Uncheck block RFC1918 Private Networks (Step 4)

Setting up AD01
- IP:  10.0.5.5
- Netmask: 255.255.255.0
- Gateway: 10.0.5.2
- Preferred DNS: 10.0.5.2
- Computer Name:  ad01-colin
- domain: colin.local

install ad stuff
- Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
- Install-ADDSForest -DomainName colin.local

Setting up MGMT01 
- ip: 10.0.5.10/24
- gateway 10.0.5.2
- dns 10.0.5.5
- hostname: mgmt01-colin

Install the following management features
- Remote server Administration tools
- role administration tools 
- AD DS and AD LDS Tools
- Dhcp server tools
- Dns server tools
- file service tools

Open Active Directory Users and Computers, create the following domain named users:
- first.lastname (domain named user)
- first.lastname-adm (domain named admin)

DNS
- Create reverse look up zone for 10.0.5.network
- create a and ptr records for FW01, mgmt01, wks01, ad01

Join wks01 to domain 
- change dns server to 10.0.5.5
