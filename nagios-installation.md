## Installing Nagios Core
```
sudo -i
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
wget --output-document="nagioscore.tar.gz" $(wget -q -O - https://api.github.com/repos/NagiosEnterprises/nagioscore/releases/latest  | grep '"browser_download_url":' | grep -o '[https://[^"]](about:blank)*')
```
Step 4:
```
tar xzf nagioscore.tar.gz
```
Step 5:
