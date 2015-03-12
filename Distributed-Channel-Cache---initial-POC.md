End goal is to remove the responsibility for each SG node to maintain a local in-memory channel cache of all changes seen in the cluster, to improve the ability to scale out a SG cluster.

## Goals of Initial POC
* Performance profiling for SG nodes using memcached bucket 
* Uncover any unexpected obstacles in swapping out the local cache

## Current in-memory cache functionality
The in-memory cache consists of a single **change cache**, which manages a collection of **channel caches**.  When a mutation is received on the server feed (TAP or DCP), it's sent to the change cache for processing.  There are some specifics in this handling worth calling out, to ensure they are carried over to an external caching approach.

Change Cache features
* Sequence buffering.  Every revision arriving on the TAP feed has a sequence number, but they are not ordered.    




## High-level design 
* Use a memcached bucket to store channel cache information, instead of in memory.  
* All sync gateway nodes do cache reads from the bucket, instead of maintaining in-memory cache.  
* Assign a single node in the SG cluster as a cache writer. 
  * Cache writer works the TAP feed, and writes a document to the channel cache bucket for each sequence/channel combination.  
  * Cache writer does the same sequence buffering done today, to ensure that contents of the channel cache are complete
  * Cache writer periodically writes 'channel clock' information to the channel cache bucket (count of writes per channel)


## Simplifications for Initial POC
* Single cache writer
* Cache writer always starts at zero with empty cache bucket.  No handling for stop/start of cache writer, appending to existing bucket 
* No cache expiry/pruning
* Single cache writer, defined with config settings
  * no election of cache writer
  * no failover/recovery for cache writer
* Cache readers poll the cache for change notification - no push notification

## Future plans
* Add ability to distribute the cache writer work across multiple nodes in the SG cluster.  Could use projector to shard the base bucket feed to multiple writers.  Additional complexity to manage sequence buffering across writers.


## Cache Readers



## Open issues/discussions

### One doc or multiple docs per channel in channel cache
We've gone back and forth about whether the representation of the channel cache in the memcached bucket should be a single document per channel (containing the cache contents), or multiple documents per channel.  
Benefits of single-doc-per-channel cache
* Simpler notification to readers (watch for updates to those docs)
* 
Drawbacks of single-doc-per-channel cache
* Performance overhead of the 'get changes since' operation for cache readers (parsing single doc to identify sequences greater than x)
* High contention on channel cache documents for high traffic channels, multiple cache writers
