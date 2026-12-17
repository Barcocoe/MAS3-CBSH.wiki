# Conf
## Cloudbase-init.conf
C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\cloudbase-init.conf
```bash
[DEFAULT]
netbios_host_name_compatibility=true
metadata_services=cloudbaseinit.metadata.services.configdrive.ConfigDriveService
config_drive_raw_hhd=true
config_drive_cdrom=true
config_drive_vfat=true

plugins=cloudbaseinit.plugins.common.mtu.MTUPlugin,
        cloudbaseinit.plugins.common.networkconfig.NetworkConfigPlugin,
        cloudbaseinit.plugins.common.sethostname.SetHostNamePlugin,
        cloudbaseinit.plugins.windows.extendvolumes.ExtendVolumesPlugin,
        cloudbaseinit.plugins.common.localscripts.LocalScriptsPlugin

local_scripts_path=C:\Program Files\Cloudbase Solutions\Cloudbase-Init\LocalScripts

allow_reboot=true
stop_service_on_exit=true
check_latest_version=false
verbose_logging=true
logdir=C:\Program Files\Cloudbase Solutions\Cloudbase-Init\log\
logfile=cloudbase-init.log
```
## Cloudbase-init-unattend.conf
C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\cloudbase-init-unattend.conf
```bash
[DEFAULT]
metadata_services=cloudbaseinit.metadata.services.configdrive.ConfigDriveService
config_drive_raw_hhd=true
config_drive_cdrom=true
config_drive_vfat=true

plugins=cloudbaseinit.plugins.common.mtu.MTUPlugin,
        cloudbaseinit.plugins.common.sethostname.SetHostNamePlugin

allow_reboot=false
stop_service_on_exit=false
check_latest_version=false
verbose_logging=true
logdir=C:\Program Files\Cloudbase Solutions\Cloudbase-Init\log\
logfile=cloudbase-init-unattend.log
```

## Unattend.xml 
C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\Unattend.xml
```bash
<?xml version="1.0" encoding="utf-8"?>
<unattend xmlns="urn:schemas-microsoft-com:unattend">

  <settings pass="generalize">
    <component name="Microsoft-Windows-PnpSysprep" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS" xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State">
      <PersistAllDeviceInstalls>true</PersistAllDeviceInstalls>
    </component>
  </settings>

  <settings pass="specialize">
    <component name="Microsoft-Windows-Deployment" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS" xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State">
      <RunSynchronous>
        <RunSynchronousCommand wcm:action="add">
          <Order>1</Order>
          <Path>"C:\Program Files\Cloudbase Solutions\Cloudbase-Init\Python\Scripts\cloudbase-init.exe" --config-file "C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\cloudbase-init-unattend.conf"</Path>
          <Description>Cloudbase-Init (specialize)</Description>
          <WillReboot>Never</WillReboot>
        </RunSynchronousCommand>
      </RunSynchronous>
    </component>
  </settings>

  <settings pass="oobeSystem">
    <component name="Microsoft-Windows-International-Core" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS" xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State">
      <InputLocale>fr-CH</InputLocale>
      <SystemLocale>fr-CH</SystemLocale>
      <UILanguage>fr-CH</UILanguage>
      <UserLocale>fr-CH</UserLocale>
    </component>
    <component name="Microsoft-Windows-Shell-Setup" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS" xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State">
      <OOBE>
        <HideEULAPage>true</HideEULAPage>
        <HideOnlineAccountScreens>true</HideOnlineAccountScreens>
        <HideWirelessSetupInOOBE>true</HideWirelessSetupInOOBE>
        <NetworkLocation>Work</NetworkLocation>
        <ProtectYourPC>3</ProtectYourPC>
        <SkipMachineOOBE>true</SkipMachineOOBE>
        <SkipUserOOBE>true</SkipUserOOBE>
      </OOBE>
      <TimeZone>W. Europe Standard Time</TimeZone>
    </component>
  </settings>

</unattend>
```

# LocalScripts
## Winrm
C:\Program Files\Cloudbase Solutions\Cloudbase-Init\LocalScripts\winrm.ps1
```bash
Start-Transcript -Path "C:\Windows\Temp\winrm-setup.log" -Append

# Profil reseau en Private
Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private

# Service WinRM
Set-Service WinRM -StartupType Automatic
Enable-PSRemoting -Force -SkipNetworkProfileCheck

# Listener HTTPS : recree seulement s'il est absent ou obsolete
$listener = Get-ChildItem WSMan:\LocalHost\Listener |
  Where-Object { $_.Keys -contains "Transport=HTTPS" }

$needsNew = $true
if ($listener) {
  $thumb = (Get-ChildItem $listener.PSPath | Where-Object Name -eq "CertificateThumbprint").Value
  $existing = Get-ChildItem Cert:\LocalMachine\My | Where-Object Thumbprint -eq $thumb
  if ($existing -and $existing.Subject -eq "CN=$env:COMPUTERNAME") { $needsNew = $false }
}

if ($needsNew) {
  if ($listener) { $listener | Remove-Item -Recurse -Force }
  $cert = New-SelfSignedCertificate -DnsName $env:COMPUTERNAME `
          -CertStoreLocation Cert:\LocalMachine\My -NotAfter (Get-Date).AddYears(5)
  New-Item -Path WSMan:\LocalHost\Listener -Transport HTTPS -Address * `
          -CertificateThumbPrint $cert.Thumbprint -Force | Out-Null
}

# Suppression du listener HTTP 5985 (non utilise)
Get-ChildItem WSMan:\LocalHost\Listener |
  Where-Object { $_.Keys -contains "Transport=HTTP" } |
  Remove-Item -Recurse -Force

# Pare-feu
if (-not (Get-NetFirewallRule -Name "WinRM-HTTPS" -ErrorAction SilentlyContinue)) {
  New-NetFirewallRule -Name "WinRM-HTTPS" -DisplayName "WinRM HTTPS" `
    -Protocol TCP -LocalPort 5986 -Action Allow | Out-Null
}

Stop-Transcript
```