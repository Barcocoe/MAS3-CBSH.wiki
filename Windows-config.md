## Ajout user
```bash
$pwd = Read-Host -AsSecureString "Password"
New-LocalUser -Name "ansible-admin" -Password $pwd -PasswordNeverExpires -AccountNeverExpires
Add-LocalGroupMember -Group "Administrators" -Member "ansible-admin"
```

## Sysprep
```bash
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:"C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\Unattend.xml"
```