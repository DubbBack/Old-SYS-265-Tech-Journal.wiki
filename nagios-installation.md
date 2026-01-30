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
sudo dnf -y install openssl-devel
```
Step 7:
```
sudo dnf -y groupinstall "Development Tools"
sudo dnf -y install gcc glibc glibc-common wget unzip httpd php gd gd-devel perl make net-snmp net-snmp-utils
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
systemctl status httpd #to ensure httpd is running
systemctl start nagios
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --reload
```
Step 13:
```
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```
