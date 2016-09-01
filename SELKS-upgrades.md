SELKS supports its own generic and standard Debian 64 bit packaging repositories. All SELKS packages by Stamus Networks are using the Debian packaging standard and routines.  

To upgrade your SELKS, you can simply do as instructed bellow.

First upgrade major components via the Debian distribution process: ::

    systemctl stop kibana
    /usr/share/elasticsearch/bin/plugin remove delete-by-query
    apt-get update && apt-get -y dist-upgrade

then finalize upgrade of ELK stack and scirius: : ::

    chown -R kibana /opt/kibana/optimize/
    /usr/share/elasticsearch/bin/plugin install delete-by-query
    systemctl restart elasticsearch
    systemctl restart kibana

It is recommended to use SELKS provided version of configuration files as they will guarantee you that the system will work correctly. So answer yes when you are asked for file overwrite might be a good idea in most cases.