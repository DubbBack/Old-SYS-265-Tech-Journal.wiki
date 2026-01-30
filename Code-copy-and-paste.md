```
sudo cp -a /usr/local/nagios/etc/objects/windowsserver.cfg /usr/local/nagios/etc/objects/windowsserver.cfg.bak.$(date +%F_%H%M) 2>/dev/null
sudo cp -a /usr/local/nagios/etc/objects/windows.cfg /usr/local/nagios/etc/objects/windowsserver.cfg
```