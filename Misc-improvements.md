## Getting fullscreen for Virtualbox users

If you have installed the desktop version of SELKS on a virtual machine(VBox), you may want to access to virtualbox features such as fullscreen display. You can do that by starting a terminal and then tape:
```bash
apt-get update && apt-get upgrade
apt-get install build-essential module-assistant
m-a prepare
```

Click on **_Install Guest Additions_**… from the **_Devices menu_**
In terminal run:

```bash
sh /media/cdrom/VBoxLinuxAdditions.run
```

You can now reboot the system and you will get fullscreen capability on the restarted SELKS.