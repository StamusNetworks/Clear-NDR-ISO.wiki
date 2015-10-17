SELKS comes with Debian standard pre-installed OpenJDK.

Elasticsearch [recommends using Oracle JAVA] (http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service.html#_installing_the_oracle_jdk) which can not be shipped by default with SELKS (Debian distro) due to licensing challenges.

If you decide to switch from OpenJDK to Oracle JAVA please follow the instructions below.

After installation though you could easily switch to Oracle Java executing the following script:  
>
root@SELKS:~# /opt/selks/Scripts/Java/setup-oracle-java_stamus.sh 

The script is part of the `selks-scripts-stamus` package of scripts and is already installed in SELKS.

That's it.

**NOTE:** This would install Java7 by default. If you would like to instal Java8 for example  this is how you do it:

After you run (you can skip this step if you have already done it once):
>
root@SELKS:~# /opt/selks/Scripts/Java/setup-oracle-java_stamus.sh 

you can do:
>
root@SELKS:~# apt-get install oracle-java8-installer

After it is finished, add
>
JAVA_HOME=/usr/lib/jvm/java-8-oracle

to your `/etc/default/elasticsearch`
Then:
>
service elasticsearch restart
>
service logstash restart

Done.