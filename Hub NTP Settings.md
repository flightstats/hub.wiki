NTP and Hub v2
==============
In Hub v2, we use time as part of key. It is imperative that the time between the hub nodes be well aligned so that sequential inserts are written and represented in write time order.
These settings have kept hub nodes within less than 1ms of each other (not necessarily the ntp server).

We can monitor the difference between all [nodes in a cluster](https://www.hostedgraphite.com/805cc7bf/b9f046ac-8ec4-4141-9e6d-5edc2b73e4d5/grafana/#/dashboard/db/hubv2?panelId=4&fullscreen)

We also verify this using our continuous testing via [locust](https://github.com/flightstats/hubv2/wiki/Load,-Testing-&-Verification)

## Modify dhcp config to allow changes to NTP

Edit /etc/dhcp/dhclient.conf

Remove the "ntp-servers" and "dhcp6.sntp-servers" items from the list in the "request" line. 

Example:
```
request subnet-mask, broadcast-address, time-offset, routers,
        domain-name, domain-name-servers, domain-search, host-name,
        netbios-name-servers, netbios-scope, interface-mtu,
        rfc3442-classless-static-routes,
        dhcp6.domain-search, dhcp6.fqdn,
        dhcp6.name-servers;
```

### Delete Files and Restart dhclient
Delete existing:
```
  sudo rm /var/lib/ntp/ntp.conf.dhcp
  sudo rm /etc/dhcp/dhclient-exit-hooks.d/ntp
  sudo rm /etc/dhcp/dhclient-exit-hooks.d/ntpdate
```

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

config for hub-v2-01.cloud-east.dev
```
server 10.11.11.5 iburst prefer maxpoll 6
peer hub-v2-03.cloud-east.dev iburst maxpoll 6
peer hub-v2-02.cloud-east.dev iburst maxpoll 6
```

```
bcorliss@hub-v2-03.cloud-east.dev:~$ sudo service ntp restart
 * Stopping NTP server ntpd                                              [ OK ]
 * Starting NTP server ntpd                                              [ OK ]
bcorliss@hub-v2-03.cloud-east.dev:~$ ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
+utility01.util. 91.189.94.4      3 u   24  128  377  107.426    0.288   0.396
*ns2.cloud-east. 10.1.11.5        4 u   79  128  377    0.884    0.185   0.276
+hub-v2-03.cloud 10.11.11.5       5 u   77  128  376    0.270    0.103   0.106
-hub-v2-02.cloud 10.11.11.5       5 u   67  128  276    0.279   -0.435   0.781
```

## Hard Reset
If an instance is very far off from the other servers:
```
sudo service hub stop
sudo service ntp stop
sudo ntpdate -s 10.11.11.5
sudo rm /var/lib/ntp/ntp.drift
sudo service ntp start
```
Monitor the results before starting the hub.