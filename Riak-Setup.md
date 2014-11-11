## Installation
```
curl https://packagecloud.io/install/repositories/basho/riak/script.deb | sudo bash
sudo apt-get install riak=2.0.1-1
```

**Don't start the riak process until the configuration is complete**

## Locations
* configuration is in /etc/riak/riak.conf
* log files are in /var/log/riak

## Storage
* Attach EBS SSD volume to /ebs
* Create folder /ebs/riak owned by the riak user
* Configure in /etc/fstab with options `defaults,nofail,data=writeback,barrier=0,noatime`
* reboot for disk options to take affect

* Follow directions for "Virtual Memory Subsystem" 
** http://docs.basho.com/riak/latest/ops/tuning/aws/#Operating-System
** http://docs.basho.com/riak/latest/ops/tuning/linux/#Storage-and-File-System-Tuning

## Configuration
Edit /etc/riak/riak.conf (use ip addresses if FQDN doesn’t work)
```
platform_data_dir = /ebs/riak
storage_backend = leveldb
listener.http.internal = <FQDN>:8098
listener.protobuf.internal = <FQDN>:8087
nodename = riak@<FQDN>
```

Verify that the open file limit is > 65536 with `ulimit -n`
If not, add these lines to /etc/security/limits.conf , and restart your ssh session.

```
*		 soft 	 nofile		131072
*		 hard	 nofile		131072
```

## Starting the cluster
### First Node
```
sudo riak start
sudo riak ping
```

### All other nodes concurrently
```
sudo riak start
sudo riak-admin cluster join riak@<node1>
```

### Once after all nodes are "joined"
```
sudo riak-admin cluster plan 
sudo riak-admin cluster commit
sudo riak-admin status | grep ring_members
```