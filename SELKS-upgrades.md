SELKS supports its own generic and standard Debian 64 bit packaging repositories. The packages are easy to find:
>
root@SELKS:~# apt-cache search stamus  
kibana-dashboards-stamus - Kibana dashboard templates.  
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

**NOTE:** All SELKS packages by Stamus Networks are using the Debian packaging standard and routines. There are no custom modifications to the kernel. It is just packaged for your convenience.

To upgrade your SELKS, you can simply do:

```bash
apt-get update && apt-get dist-upgrade
```
It is recommended to use SELKS provided version of configuration files as they will guarantee you that the system will work correctly.