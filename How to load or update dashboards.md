SELKS comes with ready to use Kibana dashboards.  

Those are in a package called  `kibana-dashboards-stamus` and are aiming at providing the most of fully enabled Suricata IDS/IPS JSON logging features available. The package is derived form the [GitHub repository located here](https://github.com/pevma/Suricata-Logstash-Templates).  

**NOTE:**  
For best user experience use with 1680 x 1050 screen resolution!! 

**NOTE:**  
If the traffic you are inspecting contains vlans - in order to use the VLAN template, make sure you have enabled vlan tracking in suricata.yaml -

```bash
 vlan:
   use-for-tracking: true
```


### Update dashboards

In order to update the Kibana dashboards you need to do the following:  

```bash
apt-get update && apt-get upgrade
rm /etc/kibana/dashboards-loaded
/etc/init.d/kibana-dashboards-stamus start
```  
This would also work:  
```bash
rm /etc/kibana/dashboards-loaded
apt-get update && apt-get upgrade
```

If you only want to upgrade ``kibana-dashboards-stamus``, you can run:
```bash
rm /etc/kibana/dashboards-loaded
apt-get update && apt-get install kibana-dashboards-stamus
```

### Reset dashboards to default ones

If you would like to just reset to the originally provided dashboards in SELKS:  
```bash
rm /etc/kibana/dashboards-loaded
/etc/init.d/kibana-dashboards-stamus start
```  

**NOTE:**  
Please make sure elasticsearch is running in order to update/reload the kibana dashboards.  

The purpose of `rm /etc/kibana/dashboards-loaded` is to make sure you would not override any Kibana dashboards of yours by accident. For example if you have used and modified an originally provided SELKS Kibana dashboard and you have saved your changes but used the same name - that dashboard will be overridden during following the instructions above.






