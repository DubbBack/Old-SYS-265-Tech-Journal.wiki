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
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Get-NetFirewallRule -DisplayName "Allow SNMP In (UDP 161)" |
    Get-NetFirewallAddressFilter | Select-Object RemoteAddress
}
```
```
Invoke-Command -ComputerName ad01-colin -ScriptBlock {
  Set-NetFirewallRule -DisplayName "Allow SNMP In (UDP 161)" -RemoteAddress 10.0.5.2,10.0.5.11
}
```
Run on nmon
```
getent hosts ad01-colin
```
### Install SNMP Service on MGMT01
Open a remote powershell session from mgmt to ad
```
Enter-PSSession -ComputerName ad01-colin
```
Enable firewall group:
```
Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
```
Exit PS session:
```
Exit-PSSession
```
Mgmt connectivity test:
```
Get-WinEvent -ComputerName AD01 -LogName System -MaxEvents 5
```