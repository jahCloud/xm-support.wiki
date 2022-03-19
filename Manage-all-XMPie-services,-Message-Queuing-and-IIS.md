```
restart-service XMP*,uStore*,w3svc,msmq
```

```
stop-service XMP*,uStore*,w3svc,msmq -force
```

```
stop-service msmq, xmp*, uStore* -force;iisreset /stop;kill -name indesign*
```

```
start-service msmq,w3svc,XMP*,uStore*
```
