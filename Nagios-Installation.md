## Installing Nagios Core
Step One:
```
sudo -i
```
```
dnf update -y 
dnf install gcc -y
dnf install perl -y
dnf install httpd -y
dnf install php php-cli php-common php-gd php-mbstring php-mysqlnd -y
dnf install wget -y
dnf -y install nmap-ncat
```
Step 2:
```
cd /tmp
```
Step 3:
```
wget --output-document="nagioscore.tar.gz" $(wget -q -O - https://api.github.com/repos/NagiosEnterprises/nagioscore/releases/latest  | grep '"browser_download_url":' | grep -o 'https://[^"]*')
```
Step 4:
```
tar xzf nagioscore.tar.gz
```
Step 5:
```
cd /tmp/nagios-*
```
Step 6:
```
dnf -y install openssl-devel
```
Step 7:
```
dnf -y groupinstall "Development Tools"
dnf -y install gcc glibc glibc-common wget unzip httpd php gd gd-devel perl make net-snmp net-snmp-utils
```
Step 8:
```
cd /tmp/nagios-4.5.11
./configure --with-command-group=nagcmd
```
Step 9:
```
make all
```
If this works then you know everything up to this point is right  
Step 10:
```
useradd nagios
groupadd nagcmd 
usermod -aG nagcmd nagios
usermod -aG nagcmd apache
```
Step 11:
```
make install
make install-init
make install-commandmode
make install-config
make install-webconf
```
Step 12:
```
systemctl enable httpd
systemctl enable nagios
systemctl start httpd
systemctl start nagios
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --reload
```
Step 13:
```
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```
## Installing Plugins:
Step One: 
```
dnf install -y 
dnf install -y gcc glibc glibc-common 
dnf install -y openssl-devel
dnf install -y make
dnf install -y perl
dnf install -y net-snmp net-snmp-utils 
dnf install -y net-snmp-devel 
dnf install -y gettext 
dnf install -y autoconf 
dnf install -y automake
```
Step Two:
```
cd /tmp
wget https://nagios-plugins.org/download/nagios-plugins-2.4.6.tar.gz
tar xzf nagios-plugins-2.4.6.tar.gz
cd nagios-plugins-2.4.6
```
Step Three:
```
./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl
make && sudo make install
systemctl restart nagios
```
Fix Error:
```
chown -R nagios:nagcmd /usr/local/nagios/var
chmod -R 2775 /usr/local/nagios/var
setsebool -P httpd_unified 1
setsebool -P httpd_can_network_connect 1
chcon -R -t httpd_sys_rw_content_t /usr/local/nagios/var/rw
setenforce 1
systemctl restart httpd
systemctl restart nagios
```
## Managing Nagios
### For a Windows Device:
Download the “NSCP-0.11.8-x64.msi from https://github.com/mickem/nscp/releases/tag/0.11.8  
When landing on the page below, enter the same options  
Also, check the box that says   
<img width="624" height="490" alt="image" src="https://github.com/user-attachments/assets/1c43593c-a8ca-4db9-aa38-88165d9d44f2" />  
If this page does not pop up, you will have to add them manually:  
This is the path to the file you must edit C:\Program Files\NSClient++   
The file is called nsclient.ini and the Type is Configuration Settings  
Make sure you have the correct permissions to edit the file:  
<img width="230" height="293" alt="image" src="https://github.com/user-attachments/assets/bbb3a3ee-f9e4-4bf8-a53d-b64cc14856b7" />  
Allow TCP port 12489 through the Windows firewall:    
```
New-NetFirewallRule -DisplayName "Allow NSClient++ 12489 Inbound" `
  -Direction Inbound -Action Allow -Protocol TCP -LocalPort 12489 `
  -Profile Domain
```
```
Restart-Service nscp
netstat -ano | findstr :12489
```
### Now back in the nagios server (nmon01) cd into the libexec directory  
```
cd /usr/local/nagios/libexec
ls
```
An attempt can then be made to check the system uptime for the Windows Server system:
```
./check_nt -H 10.0.5.10 -s NSclientpasswd -p 12489 -v UPTIME
```
If this fails try this:  
```
Get-Service nscp
Start-Service nscp
``` 
Confirm that nagios.ini is configured like the image above
```
Restart-Service nscp
netstat -ano | findstr :12489
```
Then, on Nagios (nmon01), enter this command. If it returns correctly, then you can try the check again.
```
nc -vz 10.0.5.10 12489
```
```
cd /usr/local/nagios/etc
ls
```

```
cd ./objects
ls
```

```
cp windows.cfg windowsserver.cfg
```
```
vi windowsserver.cfg
```
### Once inside windowsserver.cfg edit the template to look like the screenshots below.
<img width="625" height="443" alt="image" src="https://github.com/user-attachments/assets/9a2a9997-3aa1-4e9f-8bb1-8be13adaeb0e" />  
<img width="624" height="617" alt="image" src="https://github.com/user-attachments/assets/4c286ce2-977a-4994-b06b-80dde2cd4f3b" /> 

Change the function inside commands.cfg within the current directory  
<img width="627" height="95" alt="image" src="https://github.com/user-attachments/assets/013357de-32c7-449e-9eba-58eea25e5c10" />  

### Finally, vi for /usr/local/nagios/etc/nagios.cfg  
<img width="620" height="570" alt="image" src="https://github.com/user-attachments/assets/ca205afa-eaf5-41ec-9b39-9d0d2447a5d6" />   

```
systemctl restart nagios
```
If this fails then enter this command 
```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
This will tell you to go into windowsserver.cfg and change some of the hostnames to mgmt01-colin until the Nagios restart works (Hint: Start from bottem of the file)  
If it restarts then you have mgmt in the list of host in the nagios dashboard.  

## For a Linux Device: (web01)
Enter the following commands
```
sudo -i
```
```
dnf install -y epel-release
dnf install -y perl
dnf upgrade -y
dnf install -y wget
dnf install -y automake autoconf gcc gd gd-devel gettext glibc glibc-common make net-snmp net-snmp-utils openssl-devel tar wget
```
```
useradd nagios
passwd nagios
wget --output-document="nagios-plugins.tar.gz" $(wget -q -O - https://api.github.com/repos/nagios-plugins/nagios-plugins/releases/latest  | grep '"browser_download_url":' | grep -o 'https://[^"]*')
```
```
tar -xf nagios-plugins.tar.gz
cd nagios-plugins-2.4.12/
./configure
```
```
make
make install
chown nagios.nagios /usr/local/nagios
chown -R nagios.nagios /usr/local/nagios/libexec
wget https://github.com/NagiosEnterprises/nrpe/releases/download/nrpe-4.1.3/nrpe-4.1.3.tar.gz
tar -xf ./nrpe-4.1.3.tar.gz
```
```
cd nrpe-4.1.3/
./configure
make all
make install-config
make install-daemon
make install-plugin
make install-init
systemctl enable nrpe
vi /usr/local/nagios/etc/nrpe.cfg
```
The Nagios servers IP address should be entered into the nrpe configfile, remember to un comment it andchange the server address to 0.0.0.0.  
<img width="619" height="244" alt="image" src="https://github.com/user-attachments/assets/f06cbc5c-221f-41a1-bb69-633fea60c72c" />  
```
firewall-cmd --zone=public --add-port=5666/tcp --permanent
firewall-cmd --reload
vi /usr/local/nagios/etc/nrpe.cfg
```
Uncomment the command for check_disk and replace the ending with the hardcoded disk space check  
<img width="621" height="424" alt="image" src="https://github.com/user-attachments/assets/67f42b27-6772-4d76-bf24-f5b75cde7c8a" />  

```
systemctl start nrpe
```
### begin adding it to the Nagios dashboard
Switch back over to the nagios server nmon01  
```
dnf install epel-release -y
dnf makecache
dnf install nagios-plugins-nrpe -y
cd /usr/lib64/nagios/plugins
./check_nrpe -H 10.0.5.200
```
```
cd /usr/local/nagios/etc/objects
cp windowsserver.cfg linuxserver.cfg
vi linuxserver.cfg
```
<img width="563" height="580" alt="image" src="https://github.com/user-attachments/assets/6f53c407-30a2-4dc7-a77b-531bb450ddfe" />  
<img width="623" height="611" alt="image" src="https://github.com/user-attachments/assets/4df83d00-ddee-4404-b5ae-8c9683d5be4b" />  
Comment out this part and makes sure you change anything that is referancing the windows system to linux  
<img width="783" height="257" alt="image" src="https://github.com/user-attachments/assets/f4873b2b-aaca-4a99-bc97-00bcea7fc111" />  


```
vi commands.cfg
```
<img width="594" height="155" alt="image" src="https://github.com/user-attachments/assets/c92dcc87-bdbd-4f27-a533-0cf510114fbb" />  

```
vi /usr/local/nagios/etc/nagios.cfg
```
<img width="597" height="585" alt="image" src="https://github.com/user-attachments/assets/69c3f3d3-0cd2-451c-9835-b49567a5b3b8" />  

```
systemctl restart nagios
```
## If everything is done right your dashboard should look something like this:
<img width="994" height="699" alt="image" src="https://github.com/user-attachments/assets/dbd581c1-c6ae-4ba7-ba07-8f28af452a2b" />
