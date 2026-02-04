```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities" -ErrorAction SilentlyContinue
  Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers" -ErrorAction SilentlyContinue
}
```
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Get-Service SNMP
}
```
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Set-Service SNMP -StartupType Automatic
  Start-Service SNMP
}
```
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  netstat -ano | findstr ":161"
}
```
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Get-NetFirewallRule -DisplayName "Allow SNMP In (UDP 161)" -ErrorAction SilentlyContinue |
    Get-NetFirewallPortFilter
}
```
