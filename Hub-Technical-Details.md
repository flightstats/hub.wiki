* [overview](#overview)
* [time](#time)
* [writes](#writes)
* [reads](#reads)

## overview

The Hub is designed as a fault tolerant, highly available service for data storage and distribution.

It uses a in-process short term cache, called Spoke, to provide read after write consistency and more consistent write performance.

Long term storage is provided by [S3](http://aws.amazon.com/s3/).  It would not be difficult to use another datastore for long term storage.

## time

A key for item inserted into the hub is a combination of the current system time in UTC and a hash to break millisecond ties, {year}/{month}/{day}/{hour}/{minute}/{second}/{hash}
To provide consistent ordering for [sequential writes](https://github.com/flightstats/hub/wiki/Sequential-Write-Use-Case), the system time between the instances needs to be [coordinated](https://github.com/flightstats/hub/wiki/Hub-NTP-Settings).

## writes
Items written to the hub are immediately compressed and then assigned a key.  Each item is concurrently written to all Spoke instances.  A successful Spoke write is defined as at least 50% of the nodes.

After a successful Spoke write, the item is put on an internal bounded queue to write to S3. A triply redundant process is used to make sure that all items actually exist in S3.  We have run into sporadic issues with "successful" writes to S3 which do not actually show up.

## reads

Read requests work on the assumption that "all data is everywhere".  Concurrent requests go to Spoke and S3, and the first successful read returns.  Within Spoke, requests are made sequentially to each server, and the first successful read returns.

## callbacks

The Group Callback, Websocket and Replication all presume that items are written within 'app.stable_seconds' (default 5) of the key being assigned.
All of our deployments to EC2 have been able to meet this requirement easily.

Querying

Ordering

Spoke simplicity

Monitoring