```powershell
wmic service where "caption like 'XMP%' and Startmode<>'Disabled'" call ChangeStartmode Disabled
```

```powershell
wmic service where "caption like 'XMP%' and Startmode<>'Automatic'" call ChangeStartmode Automatic
```

