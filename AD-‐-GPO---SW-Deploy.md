Creating OU with Powershell:  
New-ADOrganizationalUnit -Name "SalesDept" -Path "OU=Departments,DC=colin,DC=local" if you want the gpo to be on the domain then remove the "OU=.....".  

Deleting an OU with Powershell:  
- Disable Protection  
Set-ADOrganizationalUnit -Identity "OU=SalesDept,OU=Departments,DC=example,DC=com" -ProtectedFromAccidentalDeletion $false
- Delete the OU:  
Remove-ADOrganizationalUnit -Identity "OU=SalesDept,OU=Departments,DC=example,DC=com" -Confirm:$false

Moving items to a different OU:
1> Move a single object  
Move-ADObject -Identity "CN=John Doe,OU=OldOU,DC=example,DC=com" -TargetPath "OU=NewOU,DC=example,DC=com"
2> Move multiple objects this requires writing a script
This would look like  
$users = @("John Doe", "Jane Smith", "Bob Johnson")  

foreach ($user in $users) {  
    $userDN = (Get-ADUser -Filter "Name -eq '$user'").DistinguishedName  
    Move-ADObject -Identity $userDN -TargetPath "OU=NewOU,DC=example,DC=com"  
}  

Searching Event Log with Powershell:  
List newer classic logs with the command: Get-EventLog -LogName System -Newest 10  
list newer modern logs with the command: Get-WinEvent -LogName System -MaxEvents 20