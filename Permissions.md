# Grants FULL permissions on files and folders for the specified user

```powershell
icacls "D:\XMPie" /grant "USERNAME:(OI)(CI)F" /T
```


# For Robocopy: assume identity of a different user, when connecting to the address specified

```powershell
NET USE \\ADDRESS\IPC$ /u:DOMAIN\USERNAME PASSWORD
```

