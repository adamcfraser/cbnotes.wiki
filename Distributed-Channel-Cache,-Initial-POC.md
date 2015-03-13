Overall goal is to remove the responsibility for each SG node to maintain a local in-memory channel cache of all changes seen in the cluster, which impairs the ability improve performance by scaling out a SG cluster.

## Current in-memory cache functionality
The in-memory cache consists of a single **change cache**, which manages a collection of **channel caches**.  When a mutation is received on the server feed (TAP or DCP), it's sent to the change cache for processing.  There are some specifics in this handling worth calling out, to ensure they are carried over to an external caching approach.

**Change Cache responsibilities**
* Sequence management.  Every revision arriving on the TAP feed has a sequence number, but they don't arrive on the feed in order. In order to service incoming 'changes since x' requests, the changes cache needs to know which contiguous sequences it has seen, so it can guarantee that the client doesn't miss any sequences.  This includes:
  * Tracking `nextSequence` - the lowest sequence not yet processed by the cache
  * Tracking pending sequences - sequences higher than nextSequence that have arridved, that need to be cached once all preceding sequences have been cached
  * Tracking skipped sequences - to avoid long blocking waiting for `nextSequence`, the changeCache has the ability to skip sequences.  (#525 functionality)
* Sequence deduplication.  There are cases where the same sequence arrives multiple times on the TAP feed.  The change cache ignores duplicate sequences
* Handling user update sequences


**Channel Cache responsibilities**
* Cache of recent sequences for the channel.  Keeps a minimum of 50 entries, maximum 500 entries.  
* Doc ID deduplication.  When a new sequence is written to the channel cache, any previous sequences sharing the same sequence are removed from the cache.  This avoids the cache getting filled with 50 (or 500) revisions of a single volatile document.  
* Tracking 'validFrom', which identifies the oldest sequence that a cache is valid from.  Any incoming queries for data older than that sequence need to be retrieved via a view query
* Executing view queries, and backfilling the channel cache from the results when appropriate.




## Distributed Channel Cache - High-level design 
* Use a memcached bucket to store channel caches.    
* All sync gateway nodes would do their cache reads from this bucket, instead of from the in-memory cache.  
* Assign a single node in the SG cluster as a cache writer. 
  * Cache writer works the TAP feed, and writes a document to the channel cache bucket for each sequence/channel combination.  
  * Cache writer does the same sequence buffering done today, to ensure that contents of the channel cache are complete
  * Cache writer periodically writes 'channel clock' information to the channel cache bucket (count of writes per channel)


## Goals of Initial POC
* Performance profiling for SG nodes using memcached bucket 
* Uncover any unexpected obstacles in swapping out the local cache

## Simplifications for Initial POC
* Single cache writer, defined based on server config
  * no election of cache writer
  * no failover/recovery for cache writer
* Cache writer always starts at zero with empty cache bucket.  No handling for stop/start of cache writer, appending to existing bucket 
* No cache expiry/pruning
* Cache readers poll the cache for change notification - no push notification

## Future enhancements
1. Add ability to distribute the cache writer work across multiple nodes in the SG cluster.  
  * Use projector to shard the base bucket feed to multiple writers.  Additional complexity to manage sequence buffering across writers.
2. Use projector on the DCP feed from the memcached bucket to manage channel update notifications to the SG cluster.  Use projector to filter the feed by channel.  Support runtime updates of the filter by SG nodes, as the set of channels they are actively monitoring.



## Cache Readers



## Open issues/discussions

### One doc or multiple docs per channel in channel cache bucket
We've gone back and forth about whether the representation of the channel cache in the memcached bucket should be a single document per channel (containing the cache contents), or multiple documents per channel.  
Benefits of single-doc-per-channel cache
* Simpler notification to readers (watch for updates to those docs)
* 
Drawbacks of single-doc-per-channel cache
* Performance overhead of the 'get changes since' operation for cache readers (parsing single doc to identify sequences greater than x)
* High contention on channel cache documents for high traffic channels, multiple cache writers


## Implementation Notes

Change Cache API used for feed processing
* DocChanged

Change Cache API used during _changes processing
* GetChangesInChannel(channel, options)
* getOldestSkippedSequence()

Change Cache API used for other processing
* GetChangeLog(channelname, since) - used by handleDumpChannel


Channel Cache API used during feed processing
* addToCache

Channel Cache API used during _changes processing
* InitLateSequenceClient
* GetLateSequencesSince
* ReleaseLateSequenceClient
* GetCachedChanges(options)
* GetChanges(options)

Channel Cache API used during other processing
* PruneCache
