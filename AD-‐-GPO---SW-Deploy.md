Creating OU with Powershell:  
New-ADOrganizationalUnit -Name "SalesDept" -Path "OU=Departments,DC=colin,DC=local" if you want the gpo to be on the domain then remove the "OU=.....".  

Deleting an OU with Powershell:  
- Disable Protection  
Set-ADOrganizationalUnit -Identity "OU=SalesDept,OU=Departments,DC=example,DC=com" -ProtectedFromAccidentalDeletion $false
- Delete the OU:  
Remove-ADOrganizationalUnit -Identity "OU=SalesDept,OU=Departments,DC=example,DC=com" -Confirm:$false

Moving items to a different OU:


 