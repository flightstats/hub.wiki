* [overview](#overview)
* [time](#time)
* [writes](#writes)
* [reads](#reads)
* [querying](#querying)
* [callbacks](#callbacks)
* [monitoring](#monitoring)

## overview

The Hub is designed as a fault tolerant, highly available service for data storage and distribution.

It uses a in-process short term cache, called Spoke, to provide read after write consistency and more consistent write performance.

Long term storage is provided by [S3](http://aws.amazon.com/s3/).  It would not be difficult to use another datastore for long term storage.

For the sake of simplicity, operations assume "all data is everywhere".  This allows us to ignore the complexity of hash rings, and also could limit the scale of hub past 10's of instances.
While we recommend a minimum cluster of 3 servers for fault tolerance, this design allows the hub to still run with just a single server.

## time

A key for item inserted into the hub is a combination of the current system time in UTC and a hash to break millisecond ties, {year}/{month}/{day}/{hour}/{minute}/{second}/{hash}
To provide consistent ordering for [sequential writes](https://github.com/flightstats/hub/wiki/Sequential-Write-Use-Case), the system time between the instances needs to be [coordinated](https://github.com/flightstats/hub/wiki/Hub-NTP-Settings).

## writes

Items written to the hub are immediately compressed and then assigned a key.  Each item is concurrently written to all Spoke instances.  A successful Spoke write is defined as at least 50% of the nodes.

After a successful Spoke write, the item is put on an internal bounded queue to write to S3. A triply redundant process is used to make sure that all items actually exist in S3.  We have run into sporadic issues with "successful" writes to S3 which do not actually show up.

## reads

Read requests work on the assumption that "all data is everywhere".  Concurrent requests go to Spoke and S3, and the first successful read returns.  Within Spoke, requests are made sequentially to each server, and the first successful read returns.

## querying

Query requests (latest, next, previous, time range, etc) work on the assumption that "all data is everywhere".  All query requests are concurrently sent to S3 and each Spoke instance.  The hub waits for all requests to return, then collates the results.

## callbacks

Group Callback, Websocket and Replication are built on the query interface, and presume that items are written within 'app.stable_seconds' (default 5 seconds) of the key being assigned.
All of our deployments to EC2 have been able to meet this timing requirement easily.

Ordering

Spoke simplicity

## Monitoring

http://hub/health will show is a specific hub host is up, and what version it is running.

The hub uses [New Relic](http://newrelic.com/) for API level monitoring.  Since all hub and spoke interactions are http, the transactions automatically show up in New Relic.

The hub also publishes detailed metrics data to [Hosted Graphite](http://hostedgraphite.com/)
HG is more useful for detailed metrics per channel and the health of the system.

Rolling Restarts & LB

