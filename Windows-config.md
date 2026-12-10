## Ajout user
```bash
New-LocalUser -Name "ansible-admin" -Password $pwd -PasswordNeverExpires -AccountNeverExpires
Add-LocalGroupMember -Group "Administrators" -Member "ansible-admin"
```