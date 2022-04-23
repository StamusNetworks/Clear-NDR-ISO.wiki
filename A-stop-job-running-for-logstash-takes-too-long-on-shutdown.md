**Old documentation**   

See -  https://github.com/StamusNetworks/SELKS/issues/239
Thanks for the contribution!

In `/etc/systemd/system/logstash.service` set the parameter:

```
TimeoutStopSec=20
```

Reload the confs:   

```
root@SELKS:~# systemctl daemon-reload 
```