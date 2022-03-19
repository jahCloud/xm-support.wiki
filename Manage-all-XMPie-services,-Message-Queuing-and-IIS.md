```powershell
restart-service XMP*,uStore*,w3svc,msmq
```

```powershell
stop-service XMP*,uStore*,w3svc,msmq -force
```

```powershell
stop-service msmq, xmp*, uStore* -force;iisreset /stop;kill -name indesign*
```

```powershell
start-service msmq,w3svc,XMP*,uStore*
```
