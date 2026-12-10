## Ajout user
```bash
$pwd = Read-Host -AsSecureString "Password"
New-LocalUser -Name "ansible-admin" -Password $pwd -PasswordNeverExpires -AccountNeverExpires
Add-LocalGroupMember -Group "Administrators" -Member "ansible-admin"
```