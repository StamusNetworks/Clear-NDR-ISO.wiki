SELKS comes with a few ready to use scripts located (packaged as `selks-scripts-stamus` and already pre-installed) at:  
> /opt/selks/Scripts

Some of the scripts include sniffing interface tune up - mainly disable NIC offloading.  
You need to disable all offloading on the sniffing network card in order for the IDS/IPS to be able to see the traffic as it is supposed to be (without checksums,tcp-segmentation-offloading and such..) Otherwise your IDPS would not be able to see all "natural" network traffic the way it is supposed to and will not inspect it properly.

You can check the current status if a particular interface using `ethtool`:  
`ehtool -k eth3`  

# Non boot persistent
Disabling NIC offloading is a must when doing IDS/IPS. You can disable the NIC offloading one time (**non boot persistent**) like so -> if your sniffing interface is for example `eth3` you could do the following:  


    root@SELKS:~# /opt/selks/Scripts/Setup/reconfigure-listening-interface_stamus.sh 
    
    Please supply a network interface for inspection (mirror or inbound)
    Example - eth1
    
    The script will make adjustments for(or in): 
        1) the interface provided
        2) kernel tuning
    INTERFACE: 
    eth3
    
    The supplied network interface is:  eth3  

The script will continue to do some extra tasks and call other scripts for execution. When done you will be presented with some statistics of what was done.You can run the script multiple times - there is no problem. 

# Boot persistent
To do a **boot persistent** disabling of the NIC offloading features on SELKS you should make sure your `/etc/network/interfaces` looks like so (example eth3 is the sniffing interface):  

     root@SELKS:~# cat /etc/network/interfaces 
    
     # This file describes the network interfaces available on your system
     # and how to activate them. For more information, see interfaces(5).
    
     # The loopback network interface
     auto lo
     iface lo inet loopback
    
     auto eth3
     iface eth3 inet manual
         pre-up ifconfig $IFACE up
         post-down ifconfig $IFACE down
         post-up /etc/network/if-up.d/idps-interface-tuneup_stamus


The script `idps-interface-tuneup_stamus` is already located in `/etc/network/if-up.d/`
Reboot to verify.

That's it.

