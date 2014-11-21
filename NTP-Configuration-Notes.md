NTP and Hub v2
==============
In Hub v2, we use time for the KV key. It is imperative that the time between the hub nodes be well aligned so that
inserts are written and represented in write time order.

Notes for NTP configuration


Modify dhcp config to allow changes to NTP
Edit /etc/dhcp/dhclient.conf
Remove the "ntp-servers" and "dhcp6.sntp-servers" items from the list in the "request" line. Example:
request subnet-mask, broadcast-address, time-offset, routers,
        domain-name, domain-name-servers, domain-search, host-name,
        netbios-name-servers, netbios-scope, interface-mtu,
        rfc3442-classless-static-routes,
        dhcp6.domain-search, dhcp6.fqdn,
        dhcp6.name-servers;

Restart dhclient
```
bcorliss@hub-v2-03.cloud-east.dev:/etc$ sudo dhclient eth0
RTNETLINK answers: File exists
 * Stopping NTP server ntpd
   ...done.
 * Starting NTP server ntpd
   ...done.
```

Edit /etc/ntp.conf
------------------
Edit ntp.conf to make the nodes peers.

https://blog.logentries.com/2014/03/synchronizing-clocks-in-a-cassandra-cluster-pt-2-solutions/

```
bcorliss@hub-v2-03.cloud-east.dev:~$ sudo service ntp restart
 * Stopping NTP server ntpd                                              [ OK ]
 * Starting NTP server ntpd                                              [ OK ]
bcorliss@hub-v2-03.cloud-east.dev:~$ ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
*utility01.util. 91.189.94.4      3 u    1   64    1  107.270   -0.283   3.394
```