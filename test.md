## Installing Nagios Core
Step One:
```
sudo -i
```
# Aslong as you are logged in to root this will exicute with no issues
```
dnf update -y 
dnf install gcc -y
dnf install perl -y
dnf install httpd -y
dnf install php php-cli php-common php-gd php-mbstring php-mysqlnd -y
dnf install wget -y
cd /tmp
wget --output-document="nagioscore.tar.gz" $(wget -q -O - https://api.github.com/repos/NagiosEnterprises/nagioscore/releases/latest  | grep '"browser_download_url":' | grep -o 'https://[^"]*')
tar xzf nagioscore.tar.gz
cd /tmp/nagios-*
dnf -y install openssl-devel
dnf -y groupinstall "Development Tools"
dnf -y install gcc glibc glibc-common wget unzip httpd php gd gd-devel perl make net-snmp net-snmp-utils
cd /tmp/nagios-4.5.11
./configure --with-command-group=nagcmd
make all
useradd nagios
groupadd nagcmd 
usermod -aG nagcmd nagios
usermod -aG nagcmd apache
make install
make install-init
make install-commandmode
make install-config
make install-webconf
systemctl enable httpd
systemctl enable nagios
systemctl start httpd
systemctl status httpd #to ensure httpd is running
systemctl start nagios
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --reload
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
cd /tmp
wget https://nagios-plugins.org/download/nagios-plugins-2.4.6.tar.gz
tar xzf nagios-plugins-2.4.6.tar.gz
cd nagios-plugins-2.4.6
./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl
make && sudo make install
systemctl restart nagios
chown -R nagios:nagcmd /usr/local/nagios/var
chmod -R 2775 /usr/local/nagios/var
setsebool -P httpd_unified 1
setsebool -P httpd_can_network_connect 1
chcon -R -t httpd_sys_rw_content_t /usr/local/nagios/var/rw
setenforce 1
systemctl restart httpd
systemctl restart nagios
```