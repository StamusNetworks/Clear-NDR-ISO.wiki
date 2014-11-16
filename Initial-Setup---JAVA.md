SELKS comes with pre-installed OpenJDK.

Elasticsearch [recommends using Oracle JAVA] (http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-service.html#_installing_the_oracle_jdk) which can not be shipped by default with SELKS (Debian distro) due to licensing challenges.

After installation though you could easily switch to Oracle Java executing the following script:  
>
root@SELKS:~# /opt/selks/Scripts/Java/setup-oracle-java_stamus.sh 

The script is part of the `selks-scripts-stamus` package of scripts and is already installed in SELKS.

That's it.