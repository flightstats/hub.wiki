### Goals

* Eliminate reliance on ZooKeeper for posting items
* Prevent "black holes" aka items which were put into S3 and are not retrievable.
* Allow paginated iteration and querying based on arbitrary time units
* Consistent ordering for "single threaded" writer
* Stable item ordering after a short time window for multi-threaded writer
* Eliminate 62 second 404 timeout
* Improve latency for items near the current time

### Solution
In attempting to achieve these goals, we've evaluated a number of technologies, including S3, DynamoDB, Riak, Cassandra, Hazelcast, Memcached, LevelDb, etc.

In the end, we have chosen to write our own short term store, named Spoke, which redundantly stores data on EBS SSDs.  We have a write behind process which stores the items in S3, and later verifies that all items really are in S3 (no black holes).
Items live in Spoke for one hour, and continue to live in S3 for the channel's TTL.

### Results
We have been very happy with the simplicity, performance and resiliency of Spoke.
Currently we are running load tests in Dev with 40% more items and 150% more bytes than our current Prod Hub volumes.  

| Action | Time (average) | Comment |
|---|---|---|
|Post Item| 15 ms ||
|Get Item| 12 ms | from Spoke|
|Get Item| 35 ms | from S3 |
|Minute Query| 26 ms | ~90 items from Spoke|
|Hour Query|93 ms| ~5K items mostly from Spoke|
|Day Query | 25 s| ~130K items mostly from S3|

### Questions
One concern which has been expressed repeatedly is to have stable ordering of items over time.  Using Spoke, ordering is stable after a 250ms lag from the current time.  In most cases, ordering is stable with a 5ms lag.
One option is for the Hub to not return results (time query, iteration, group callback, etc) from the unstable window unless expressly requested (query parameter, etc).  The Hub could also return a flag that the results potentially contains unstable ordering.

