## Overview
Currently, a hub cluster is 3 nodes.  Three nodes is the minimum required to have redundancy during a rolling restart.

While vertical scaling of hub clusters has been viable for the last 3 years, AWS instance sizes increase by a factor of two, which means the cost also doubles for each step increase.
It would be valuable to scale horizontally, to allow more incremental additions to capacity, and to tune the cluster's parameters according to it's usage.

Adding a fourth node would add more overhead to writes and queries, and the size of the cluster's Spoke cache would not be increased.

## Proposal

Use consistent hashing to map channel names to values from 0 to 99.
Use the channel's hash to determine the 3 nodes responsible for all of the data in that channel.
Leverage Spoke's short cache lifetime (typically 6 hours) to simplify the transition from N to N+1 nodes.
During the transition phase, continue to read, write and query all data from the N nodes.
In addition, all writes will be written to the N+1 nodes.
At the end of the transition time, begin using the N+1 mapping for all reads, writes and queries.
Limit transitions to a single node at a time.

## 3 Nodes to 4 Nodes Example

In a 3 node cluster, all the nodes have all the data.

| Node 1 | Node 2 | Node 3 |
| --- | --- | --- |
| 0 - 99 | 0 - 99 | 0 - 99 |

In a 4 node cluster, all the nodes have 3/4ths of the data.

| Node 1 | Node 2 | Node 3 | Node 4 |
| --- | --- | --- | --- |
| 0 - 24 | 0 - 24 | 0 - 24 | |
| | 25 - 49 | 25 - 49 | 25 - 49 |
| 50 - 74 | | 50 - 74 | 50 - 74 |
| 75 - 99 | 75 - 99 | | 75 - 99 |

During the transition from 3 nodes to 4 nodes, all reads and queries will go to the original 3 nodes.
All writes will go to the 3 nodes, and some writes will also go to node 4.
At the end of the transition time (spoke cache lifetime), all requests will be served according to the four node mapping.

In this example, for a channel hashing to 45, writes will go to all four nodes.

Adding a fourth node will increase Spoke writes by 25%, only during the transition time.

## 4 Nodes to 5 Nodes Example

In a 5 node cluster, all the nodes have 3/5ths of the data.

| Node 1 | Node 2 | Node 3 | Node 4 | Node 5 |
| --- | --- | --- | --- | --- |
| 0 - 19 | 0 - 19 | 0 - 19 | | |
| | 20 - 39 | 20 - 39 | 20 - 39 |  |
| | | 40 - 59 | 40 - 59 |  40 - 59 |
| 60 - 79 | | | 60 - 79 | 60 - 79 |
| 80 - 99 | 80 - 99 | | | 80 - 99 |

During the transition from 4 nodes to 5 nodes, all reads and queries will be handled by the 4 node mapping.
In addition, all writes will use both mappings.

In this example, for a channel hashing to 45, writes will go to nodes 2, 3, 4 and 5.
For a channel hashing to 78, writes will go to nodes 1, 2, 4 and 5.

Adding a fifth node will increase Spoke writes by 21.7%, only during the transition time.
Adding a 6th, 7th and 8th node will increase Spoke writes by 20%, 19% and 18.5%.

## Hashing

We need to choose an algorithm that:
* is quick
* is consistent over time
* has random dispersal over the range
* produces large changes in output for small changes in input

## Clustering Mechanism

The state of the cluster (which nodes are responsible for which ranges) will be stored in ZooKeeper.
We will use FQDN to identify nodes in the mapping.

When a new node attempts to join an existing cluster:
1. The new node starts the hub process
2. The hub startup, after self testing, automatically asks to join the cluster
3. The cluster enters the transition phase, making additional writes
4. After a period greater than the Spoke cache lifetime, the cluster switches to the new mapping.

At any time during the transition phase, the new node can be added to the load balancer, as hub requests can be handled by any node.

Removing a node will follow the same process, except it will not be automated.
It will require a manual administrative command to start.

## Summary

Using this strategy, we will be able to change the cluster size by a node at a time.
The changes are low risk, as we are adding at most 25% more writes.




