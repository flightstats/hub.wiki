To support the use case of more quickly extracting large volumes of data from the Hub for data analysis - and general optimization of reading/writing to the Hub, we will be deprecating the SINGLE (and also BOTH) storage options for channels.

### The transition plan

**Deprecate** SINGLE and BOTH - only allow BATCH.  Read strategy, always attempt to read the batch first, on 404, read single.  All new data will be batch.  Existing data can be batch or single but can still be read.  Backfill and deletion of single data can happen at our leisure.  This will improve read and write performance for all data from the time of the deployment of the change.

**Backfill** - for channels that are both - traverse data set, creating batches where they don't already exist.   This will increase read performance for data written prior to the "deprecation" deployment. 

**Deletion** - eventually, we can remove single data.  This will not change performance, but will reduce S3 storage cost.  This is only interesting for channels with a long TTL as short TTL channel's single payloads will naturally expire in a reasonable time frame.