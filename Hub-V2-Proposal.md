# Overview

The current Hub API presents a sequenced linked list view of data in channels.  
Currently Zookeeper (ZK) is responsible for maintaining and persisting sequences, and maintaining the time interface. 

Due to recent issues encountered with ZK during the AWS maintenance window, and the ZK outage in staging, we want to 
remove ZooKeeper as a point of failure for the Hub's Write and Read processes. 
We know that cursors in zookeeper are difficult to recover if the entire zookeeper cluster goes down.  

We have also seen issues in Prod & Staging where a missing item (typically due to a S3 write failure) leaves a whole
in the Sequence, which can't be filled.  This requires all clients to be able to handle this scenario.

# Proposed solution (time based API)
The long term fix for this is to eliminate sequential keys and replace the API with a time centric interface that doesn’t 
require coordination between servers for PUTs of items.

# API & Functionality

Most calls to the Hub will remain the same, or change very slightly. 

**[Hub v2 API README](https://github.com/flightstats/hub/wiki/Hub-v2-API)**

The `next` and `previous` links will change from links to explicit items to links with a redirect.

The uri for items will change from a sequence number to a time format:
`http://hub/channel/stumptown/2013/04/23/20/42/31/{hash}`
Removing the hash from the end of the uri will return the uris of all items in that second.
Removing the minute will return the uris of all items in that minute, etc.
Variants of this are also possible, such as “get all of the uris starting at time T for the next period P”.

GET on a specific item will return 410 - Gone when that item is outside of the TTL.

Channel creation will change slightly, using a single idempotent PUT operation for creation and modification.  
Vestigial API items such as `ttlMillis`, `contentSizeKB` and `peakRequestRateSeconds` will be removed.

The APIs for List Channels, Tags, Replication, Provider, WebSocket, Group Callback and the Encrypted Hub will stay the same.


# Anticipated Benefits
## Single Data Store
The current design requires ZK and S3 to be in sync for each PUT.  Moving to a time based API will allow the Hub to use 
a single data store operation for each PUT.  This will reduce the number of failure points in the PUT process, 
reducing the chances of downtime and data loss.

## Performance and scaling
Removing ZK from PUT will remove ~10ms per call.  It will also increase the throughput of the system, as current 
channel rates > 5 items/second causes contention within ZK.

## Read after Write consistency
We plan to develop this solution using S3 Regions which support read-after-write consistency, which means we will be 
targeting US-West first, and evaluating options for supporting US-East.
This will eliminate the 62 second wait time for 404s.

## Simpler Historical Data Retrieval
The new time api will make it much easier for clients to stream the historical item uris out of the Hub.

## Hub Code Simplicity 
Removing ZK from the PUT will allow us to remove hundreds of lines of code

# Client
DDT team will be providing a reference java client.

# Transition from v1 to v2
Hub v1 will be maintained for a period of time as separately deployed instances.  Data from v1 will be replicated to 
v2 using v2 time based urls.