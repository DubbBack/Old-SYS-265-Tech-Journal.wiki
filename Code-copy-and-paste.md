```
sudo cp -a /usr/local/nagios/etc/objects/windowsserver.cfg /usr/local/nagios/etc/objects/windowsserver.cfg.bak.$(date +%F_%H%M) 2>/dev/null
sudo cp -a /usr/local/nagios/etc/objects/windows.cfg /usr/local/nagios/etc/objects/windowsserver.cfg
```
```
cd /tmp/nagios-4.5.11
sudo make install-config
```
```
ls -la /usr/local/nagios/etc/objects
```
```
grep -n "cfg_file\|cfg_dir" /usr/local/nagios/etc/nagios.cfg
```
```
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities" -ErrorAction SilentlyContinue
  Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers" -ErrorAction SilentlyContinue
}
```