SELKS supports its own generic and standard Debian 64 bit packaging repositories. All SELKS packages by Stamus Networks are using the Debian packaging standard and routines. There are no custom modifications to the kernel. It is just packaged for your convenience.

To upgrade your SELKS, you can simply do:

```bash
apt-get update && apt-get dist-upgrade
```
It is recommended to use SELKS provided version of configuration files as they will guarantee you that the system will work correctly. So answer yes when you are asked for file overwrite might be a good idea.