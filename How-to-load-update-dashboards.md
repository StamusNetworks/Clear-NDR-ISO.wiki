SELKS comes with ready to use Kibana dashboards.  

Those are in a package called  `kibana-dashboards-stamus` and are aiming at providing the most of fully enabled Suricata IDS/IPS JSON logging features available. The package is derived form the [GitHub repository located here](https://github.com/pevma/Suricata-Logstash-Templates).  
SELKS packages are easy to find:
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
# apt-get update && apt-get upgrade
# rm /etc/kibana/dashboards-loaded
# /etc/init.d/kibana-dashboards-stamus start
```  
This would also work:  
```bash
# rm /etc/kibana/dashboards-loaded
# apt-get update && apt-get upgrade
```  
If you would like to just reset to the originally provided dashboards in SELKS:  
```bash
# rm /etc/kibana/dashboards-loaded
# /etc/init.d/kibana-dashboards-stamus start
```  

**NOTE:** Please make sure elasticsearch is running in order to update/reload the kibana dashboards.  

The purpose of `rm /etc/kibana/dashboards-loaded` is to make sure you would not override any Kibana dashboards of yours by accident. For example if you have used and modified an originally provided SELKS Kibana dashboard and you have saved your changes but used the same name - that dashboard will be overridden during following the instructions above.






