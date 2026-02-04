# Lab: Network Management 
### Prerequisites
- Set up web01: 10.0.5.200/24; web01-Name; usual setup
- AD is happy, & DNS Names are resolving
### Configure fw01's SNMP Service
- Figure out how to enable SNMP services on pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact. 
- Figure out how to restart the SNMP service  
On mgmt01 browse to the fw01 ip to configure the pfsense console and setup the SNMP service.  

If there are no issues in the snmp status then use this to 
### Configure nmon01
You should have a newly provisioned Linux server called nmon01  

- 10.0.5.11/24, DNS’s IP, add domain to the search suffix in network, hostnamed, nmon01-yourname, records, sudo named user, disable root SSH, and manage with your sudo account via PuTTY or Powershell/SSH from mgmt01 (FYI: last reminder)
- Install and Test SNMP Client on nmon01  

Using these commands you can setup the snmp client on nmon01.  
```
sudo -i
```
```
sudo yum install net-snmp-utils
sytemctl restart snmpd
systemctl status snmpd
``` 
Confirm everything is correct by getting the deliverable: 
```
snmpwalk -Os -c SYS265 -v2c fw01-colin system
```
### Deliverable 1.  
Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname).  The output should look similar to this:
<img width="596" height="391" alt="image" src="https://github.com/user-attachments/assets/b98f60c3-0d3e-43eb-8d4b-7c43a3a601fd" />  

## Install SNMPD (a SNMP Server) on web01:
By now you should be remotely managing your Linux systems from MGMT01 via PuTTY or Powershell/SSH and a named sudo account.  
The default snmp configuration does not suit our purpose. Make a backup copy of /etc/snmp/snmpd.conf 
### and create a new/blank version.   
- Edit your new snmpd.conf to reflect the following contents (these should be the only four lines in the file)
- enable and start the snmpd service
- check the status of the snmpd service and debug any errors
- allow port 161/udp or the snmp service through the firewall permanently
- From nmon01, query web01  
These commands will allow you to install and configure snmp on web01
```
yum install net-snmp-utils net-snmp
cp /etc/snmp/snmpd.conf /etc/snmp/outdated-snmp.conf
rm snmpd.conf
vi snmpd.conf
```
in the empty file you created put these lines:  
<img width="475" height="167" alt="image" src="https://github.com/user-attachments/assets/fa324d5e-5af1-44e9-b375-fa9622712892" />  
Then restart the snmpd service and try an snmpwalk for web01 from NMON01:  
```
systemctl restart snmpd
snmpwalk -Os -c SYS265 -v2c web01-colin system
```
### Deliverable 2.  Provide the output from the following command run on nmon01.  
<img width="843" height="295" alt="image" src="https://github.com/user-attachments/assets/f1ade795-790b-49b2-bee9-ed95845156b1" />  

## Install SNMP Service on AD01
- Figure out how to install the SNMP Service Feature on AD01 using Server Manager on MGMT

- On MGMT01 open server manager and add the feature to ad01 for snmp: 
- Configuring SNMP on mgmt open services.msc -> connect to another computer: AD01 -> Confirm SNMP service running
- Next, go to compmgmt.msc -> connect to another computer: AD01
- got to Services and Applications -> services -> SNMP service properties -> Security tab:  

### Add new community name: 
SYS 265   
Select Accept SNMP packets from these hosts  
Add: 10.0.5.2 (fw01-colin)  
Restart SNMP Service  
### Allow SNMP through the Windows Firewall on AD01:  
Remote PowerShell (run on MGMT01)  
Open the firewall to allow snmp:  
Create the SNMP inbound firewall rule on AD01:  
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  New-NetFirewallRule -DisplayName "Allow SNMP In (UDP 161)" `
    -Direction Inbound -Protocol UDP -LocalPort 161 -Action Allow -Profile Any
}
```
Verify the rule exists  
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Get-NetFirewallRule -DisplayName "Allow SNMP In (UDP 161)" |
    Get-NetFirewallPortFilter
}
```
Set the firewall rule  
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Set-NetFirewallRule -DisplayName "Allow SNMP In (UDP 161)" -RemoteAddress 10.0.5.2
}
```
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  $mgr = "10.0.5.11"
  $path = "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers"

  $props = (Get-ItemProperty -Path $path).PSObject.Properties
  $existing = $props | Where-Object { $_.Name -match '^\d+$' } | Select-Object -ExpandProperty Value

  if ($existing -contains $mgr) {
    "PermittedManagers already contains $mgr"
  } else {
    $nums = $props | Where-Object { $_.Name -match '^\d+$' } | ForEach-Object { [int]$_.Name }
    $next = if ($nums) { ($nums | Measure-Object -Maximum).Maximum + 1 } else { 1 }
    New-ItemProperty -Path $path -Name "$next" -Value $mgr -PropertyType String -Force | Out-Null
    "Added PermittedManager #$next = $mgr"
  }

  Restart-Service SNMP
}
```
On nmon try and snmpwalk for ad01:
```
snmpwalk -os -c SYS265 -v2c 10.0.5.5 system
```

## Install SNMP Tools on MGMT01
- Figure out how to install the SNMP-Tools Remote Administration Feature on MGM01
- Enable Remote Management on AD01
### Install SNMP Tools
In Server Manager go to Add Roles and Features and check the features:
* Remote Server Administration Tools
* > Feature Administration Tools
* > Role Administration
* SNMP Service

Remote Computer Management does not work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message.
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
}
```


You will need to fix this by invoking a remote PowerShell session with AD01 from mgmt01.  


Change the firewall rules by enabling the "Remote Event Log Management" Firewall group.


Try your Remote Computer Management session again and the error should go away.

SNMP Service Security Properties on AD01
* Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01.
* Restart the SNMP Service on ad01

### Query AD01 from nmon01  
From nmon01, find out how much snmp information is available.  In this case, 11843 lines were returned from the SNMP query to ad01.


Deliverable 3.  Provide the output of the SNMP system values on ad01 with the following command
<img width="713" height="128" alt="image" src="https://github.com/user-attachments/assets/f2e3490c-dd9b-4e33-9daf-403feb22a307" />  

### Capturing snmp packets nmon01->web01
On web01, run [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html) listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in [ASCII (https://en.wikipedia.org/wiki/ASCII) format.  
### On nmon01, run your previous system query against web01.
```
dnf install -y tcpdump
```
```
tcpdump -i ens18 -nn -vv -A -c 10 '(udp port 161 or tcp port 161) and host 10.0.5.11'
```
### On nmon01: 
```
snmpwalk -v2c -c SYS265 10.0.5.200 system
```
If you are seeing packets under the tcpdump then you know that its working
Deliverable 4.  Provide a screenshot from the tcpdump session on web01 that shows the clear text community string.  Remember, anyone in a position to grab packets between nmon01 and the target can see this string.