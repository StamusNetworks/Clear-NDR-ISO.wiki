Logrotate
---------

There is also automatic log rotation implemented in ``/etc/logrotate.d/suricata``  ::

 /var/log/suricata/eve.json {
	daily
	rotate 30
        olddir /var/log/suricata/StatsByDate/
	compress
	missingok
	notifempty
	dateext
	copytruncate
 }