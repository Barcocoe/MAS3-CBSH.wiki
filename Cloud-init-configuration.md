## init.conf
```bash
[DEFAULT]
username=ansible-admin
groups=Administrators
inject_user_password=true
first_logon_behaviour=no

netbios_host_name_compatibility=true
metadata_services=cloudbaseinit.metadata.services.configdrive.ConfigDriveService
config_drive_raw_hhd=true
config_drive_cdrom=true
config_drive_vfat=true

plugins=cloudbaseinit.plugins.common.mtu.MTUPlugin,
        cloudbaseinit.plugins.common.sethostname.SetHostNamePlugin,
        cloudbaseinit.plugins.common.networkconfig.NetworkConfigPlugin,
        cloudbaseinit.plugins.windows.createuser.CreateUserPlugin,
        cloudbaseinit.plugins.common.setuserpassword.SetUserPasswordPlugin,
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
## unattend.conf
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

## unattend.xml
```bash
<settings pass="oobeSystem">
  <component name="Microsoft-Windows-International-Core" processorArchitecture="amd64" publicKeyToken="31bf3856ad364e35" language="neutral" versionScope="nonSxS" xmlns:wcm="http://schemas.microsoft.com/WMIConfig/2002/State">
    <InputLocale>fr-FR</InputLocale>
    <SystemLocale>fr-FR</SystemLocale>
    <UILanguage>fr-FR</UILanguage>
    <UserLocale>fr-FR</UserLocale>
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
  </component>
</settings>
```