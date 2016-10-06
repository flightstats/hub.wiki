## Goals
* Re-use the temporal APIs of the Hub for data that is not created now.
* Preserve the immutability contract of data and ordering in stable data.
* Provide a way for multithreaded writes of historical data.
* Provide a way to unwind changes or delete historical data that isn't stable yet.

## Proposed Change
* New channel type that allows item modification before a predefined point in time, the mutability line, all items after are considered "stable".
* Normal Hub channel rules and expectations apply to the stable portion of the data (e.g. normal inserts, webhooks, replication, etc.)
* Items can be inserted or deleted in any order, allowing for multithreading, before the predefined point.
* Once the changes are final you can move the mutability line earlier in time making all points after it "stable".
* These channels have no TTL as they're intended for long term storage.
* Existing channels can be converted to this type by someone with admin access.
* This would replace the current notion of "Historical Channels"

## How this all works
A new channel is created with the mutability line set to "now". This is effectively the same as a normal channel creation. New data can be inserted linearly moving forward in time.

```
time -------------------|>
                       now
```

While the real-time inserts are happening a multithreaded writer is inserting and deleting items at various points in time prior to the mutability line.

```
               unstable |  stable  |
time -------------------|---------->
                                  now
```

Once you're happy with the historical data, the mutability line can be moved backwards, making the previously unstable data "stable".

```
             |       stable        |
time --------|--------------------->
                                  now
```
