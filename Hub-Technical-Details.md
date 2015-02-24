* [overview](#overview)
* [time](#time)
* [writes](#writes)

## overview

The Hub is designed as a fault tolerant, highly available service for data storage and distribution.

It uses a in-process short term cache, called Spoke, to provide read after write consistency and more consistent write performance.

Long term storage is provided by [S3](http://aws.amazon.com/s3/).  It would not be difficult to use another datastore for long term storage.

## time

A key for item inserted into the hub is a combination of the current system time in UTC and a hash to break millisecond ties, {year}/{month}/{day}/{hour}/{minute}/{second}/{hash}
To provide consistent ordering for [sequential writes](https://github.com/flightstats/hub/wiki/Sequential-Write-Use-Case), the system time between the instances needs to be [coordinated](https://github.com/flightstats/hub/wiki/Hub-NTP-Settings).

## writes
Items written to the hub are immediately compressed and then assigned a key.  Each item is concurrently written to all Spoke instances.  A successful write is defined as at least 50% of the nodes:
* 1 node requires 1 write
* 2 nodes requires 1 write
* 3 nodes requires 2 writes
* 4 nodes requires 2 writes
* 5 nodes requires 3 writes
...

todo ...

Querying

Ordering

Spoke simplicity

Monitoring