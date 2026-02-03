## Configure SNMP Server on the Nagios Server
```
sudo -i
```
```
dnf -y install postfix s-nail cyrus-sasl-plain
systemctl enable --now postfix
```
```
vi /etc/postfix/main.cf
```
### Add these lines and then go all the way to the bottem of the file and comment out where it says "smtp_tls_security_level = may" 
<img width="613" height="386" alt="image" src="https://github.com/user-attachments/assets/d41ad250-9d3c-4d96-85a5-622cf3426856" />

Create the password file putting the following line in it  
[smtp.gmail.com]:587 colin.woodrow@mymail.champlain.edu:DubbBack4Days!
```
vi /etc/postfix/sasl_passwd
```
```
chmod 600 /etc/postfix/sasl_passwd
postmap /etc/postfix/sasl_passwd
systemctl restart postfix
```