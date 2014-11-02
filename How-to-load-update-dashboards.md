SELKS comes with ready to use Kibana dashboards.  
Those are in a package called  `kibana-dashboards-stamus`. The package is created form the `GitHub repository located here <https://github.com/pevma/Suricata-Logstash-Templates>`_  :
>
root@SELKS:~# apt-cache search stamus  
**kibana-dashboards-stamus** - Kibana dashboard templates.  
kibana-stamus - Kibana dashboard interface  
selks-scripts-stamus - SELKS Scritps by StamusN.  
linux-firmware-image-3.14.22-stamus - Linux kernel firmware, version 3.14.22-stamus  
linux-firmware-image-3.14.23-stamus - Linux kernel firmware, version 3.14.23-stamus  
linux-headers-3.14.22-stamus - Linux kernel headers for 3.14.22-stamus on amd64  
linux-headers-3.14.23-stamus - Linux kernel headers for 3.14.23-stamus on amd64  
linux-image-3.14.22-stamus - Linux kernel, version 3.14.22-stamus  
linux-image-3.14.22-stamus-dbg - Linux kernel debugging symbols for 3.14.22-stamus  
linux-image-3.14.23-stamus - Linux kernel, version 3.14.23-stamus  
linux-image-3.14.23-stamus-dbg - Linux kernel debugging symbols for 3.14.23-stamus  
root@SELKS:~#  

**NOTE:** All SELKS packages by Stamus Networks are using the Debian packaging standard and routines. There are no custom modifications. It is just that the software is packaged for your convenience.

In order to update the Kibana dashboards you need to do the following:  

```bash
apt-get update && apt-get upgrade
rm /etc/kibana/dashboards-loaded
/etc/init.d/kibana-dashboards-stamus start
```
NOTE: Please make sure elasticsearch is running in order to update/reload the kibana dashboards.






