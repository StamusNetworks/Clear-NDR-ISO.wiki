SELKS comes with Debian standard pre-installed OpenJDK.

Elasticsearch [recommends using Oracle JAVA] (https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-service.html#_installing_the_oracle_jdk) which can not be shipped by default with SELKS (Debian distro) due to licensing challenges.

If you decide to switch from OpenJDK to Oracle JAVA please follow the instructions below.  
Make sure you have the system up to date - [SELKS Upgrades] (https://github.com/StamusNetworks/SELKS/wiki/SELKS-upgrades)

In general after installation of SELKS though you could easily switch to Oracle Java executing the following script:  
>
root@SELKS:~# /opt/selks/Scripts/Java/setup-oracle-java_stamus.sh 

The script is part of the `selks-scripts-stamus` package of scripts and is already installed in SELKS.

That's it.

**NOTE:** This would install Java8 by default - oracle-java8-installer and libc6-dev packages.

Check if everything is up and running:
>
systemctl status elasticsearch
>
systemctl status logstash

If not:
>
systemctl restart elasticsearch
>
systemctl restart logstash

Done.