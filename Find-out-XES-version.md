```powershell
(Get-Item d:\XMPie\XMPieExec\XMPAwsSesExProvider.dll).VersionInfo.FileVersion
```
or
```powershell
wmic datafile where "Name='d:\\XMPie\\XMPieExec\\XMPAwsSesExProvider.dll'" get Version /value
```
