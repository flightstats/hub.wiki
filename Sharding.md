## Overview

In evaluating sharding data among Spoke servers, we looked at how 3 different strategies work with the Hub:
* Mod Ring
    1. Hash the sharding key (channel name) 
    1. Mod the key hash by the number of servers.
    1. Use that server and next two servers (in node order)
* Equal Ranges
    1. Divide the hash space into N equal ranges
    1. Assign each range to servers in hashed order
    1. Hash the sharding key (channel name) 
    1. Divide the hash by the range size to determine the first node
    1. Use that server and next two servers (in hash order)
* Consistent Hashing
    1. Assign each server to many (256+) positions in the hash ring
    1. Hash the sharding key (channel name) 
    1. Find the first server on the ring after the key hash 
    1. Use that server and next two servers (in hash ring order) 
    
## Assumptions

* We want to meet all the goals listed in [Horizontal-Scaling](Horizontal-Scaling).
* We will maintain a list of the current and older ring maps to determine available servers based on time
* These time ranges will slightly overlap to cover race conditions

## Performance Impacts

During any cluster membership changes, some operations will have to make more requests to answer
certain questions.  We can calculate the number of additional requests numerically:

### Adding and Removing a Node

The numbers are the percent increase in the number of requests over normal operations.

|lower nodes|higher nodes|Mod Ring|Equal Ranges|Consistent Hashing|
|---|---|---|---|---|
|3|4|25%|25%|25%|
|4|5|40|21.7|20|
|5|6|50|20|16.9|
|6|7|57|19|14.4|
|7|8|62.5|18.5|12.6|

### Rolling Restart

|Nodes|Mod Ring|Equal Ranges|Consistent Hashing|
|---|---|---|---|
|4|25.0|25|33.3|
|5|40.0|21.7|33.3|
|6|50.0|20|33.3|
|7|57.2|19|33.3|
|8|62.5|18.5|33.3|

We can see that the performance impact of Mod Ring increases as we increase the number of nodes, removing this from the competition.   
While Consistent Hashing decreases in impact for adding and removing nodes, the impact is constant at 33% for rolling restarts.   
Equal Ranges decreases in impact as servers are added in both cases, though the impact is larger than Consistent Hashing for adding and removing nodes.   

## Effects on Spoke Operations
Where do these performance impacts apply?

### Writes
We will always write to the 3 available servers, and require that at least two of those writes succeed.
If only two servers are available, we write to both.   
The number of writes will not be impacted by cluster changes, however, the servers responsible for the writes will change.

### Item Reads
Based on the item key, we can determine the state of the cluster at the time that item was written.   
Performance impacts will be minimal, as they will only apply during the small overlap periods.

### Time Specific Queries
Second and Minute time queries will only have an impact during the overlap periods.   
Hour and Day queries are rare enough (<1% of total requests) to have a negligible impact.

### Direction Queries
Direction queries include /next, /previous, /latest and /earliest    
Direction queries will be impacted, as we don't know how far into the cache we will need to go, and the lowest latency solution 
is to query all possible servers simultaneously.

## Effect on Existing Hub Usage Patterns
  
Our three production hub clusters have very different usage patterns.

|(rps) | Cluster A | Cluster B | Cluster C |
| --- | --- | --- | --- |
|Write|17%|14%|11%|
|Read|39%|15%|6%|
|Time Query|34%|0%|82%|
|Direction Query|9%|71%|0%|

Now we can estimate the increase in requests during a four node cluster rolling restart.   
To estimate the impact of the overlap periods, we will assume each one is one minute, so 5 events will be 5/60 = 8.3% over an hour.   
For a 25% impact (Equal Ranges), this is 2.1%.   
For a 33% impact (Consistent Hashing), this is 2.8%.  So not much in either case.

|Equal Ranges|Cluster A|Cluster B|Cluster C|
|---|---|---|---|
|Write|17%|14%|11%|
|Read|40%|15%|7%|
|Time Query|35%|0%|84%|
|Direction Query|12%|89%|1%|
|Increase|3.9%|18.1%|2.0%|

|Consistent Hashing|Cluster A|Cluster B|Cluster C|
|---|---|---|---|
|Write|17%|14%|11%|
|Reads|40%|15%|7%|
|Time Queries|35%|0%|84%|
|Direction Query|12%|95%|1%|
|Increase|5.1%|23.9%|2.6%|

Adding and Removing a 4th node has the same impact for Equals Ranges and Consistent Hashing.

|Consistent Hashing|Cluster A|Cluster B|Cluster C|
|---|---|---|---| 
|Write|17%|14%|11%|
|Reads|39%|15%|6%|
|Time Query|34%|0%|82%|
|Direction Query|12%|89%|1%|
|Increase|2.7%|17.8%|0.5%|

## Load Balancing

Consistent Hashing has the advantage of spreading the load uniformly across all servers. 
In a 4 node cluster, node 0 will be grouped in these 3 arrangements:   
[0, 1, 2]   
[0, 2, 3]   
[0, 1, 3]   

In contrast, Equal Ranges will only group node 0 as [0, 1, 2].   
While the load is not evenly distributed, this does provide an advantage that when debugging an issue, the engineer can 
always know precisely which servers are involved in a processing a request.




