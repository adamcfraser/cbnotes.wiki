Overall goal is to remove the responsibility for each SG node to maintain a local in-memory channel cache of all changes seen in the cluster, which impairs the ability improve performance by scaling out a SG cluster.

## Goals of Initial POC
* Performance profiling for SG nodes using memcached bucket 
* Uncover any unexpected obstacles in swapping out the local cache

## Distributed Channel Cache - Initial POC - High-level design 

`Note: The following describes an initial implemention, intended to evaluate the above criteria.  See below for more discussion on subsequent functionality, including multiple cache writers, advanced sequence processing, etc.`

Use a memcached bucket to store the channel cache data.  Define a key based on channel name and sequence number to allow fast, key-based retrieval of sequences for a given channel.  All sync gateway nodes would do their cache reads from this bucket.    

Initially, assign a single node in the SG cluster as the cache writer. Cache writer works the TAP feed as today, and writes to the channel cache bucket for each sequence/channel combination.  The cache writer does the same sequence buffering that's done today, to ensure that contents of the channel cache are complete .  The cache writer periodically writes channel clock information to the channel cache bucket (count of writes or high sequence per channel), for use in notification.

## Simplifications made for Initial POC
* Single cache writer, defined based on server config
  * no election of cache writer
  * no failover/recovery for cache writer
* Cache writer always starts at zero with empty cache bucket.  No handling for stop/start of cache writer, appending to existing bucket 
* No cache expiry/pruning
* Cache readers poll the cache for change notification - no push notification

#Next Steps

## Multiple Cache Writers

We'll want the ability to distribute the cache writer work across multiple nodes in the SG cluster.  The 2i projector/router components could be used to distribute the DCP feed to multiple nodes for cache processing.  The main challenge here will be around sequence processing - with multiple cache writers, we can't rely on a single node to manage sequence buffering.  

More work needs to be done to identify the right approach - some options include:
* Have all cache writers do a blind write to the cache (no sequencing).  A separate bot process would work the DCP feed for the cache bucket, and calculates the current low/high sequence number information.  This shares some functionality with the parallel channel cache write enhancement that's been added for the in-memory node - the bot would update the safe high sequence clock, and cache readers would use that sequence as the endkey for cache queries.
* Use the Couchbase Server vbucket sequence information to construct a logical timestamp, and use that in place of our current sequence number.  Similar calculation is being used by 2i, although this timestamp approach has some aspects that may not be ideal for replication (in particular the size of the full timestamp - 1024 {vbucket,sequence} tuples).  
* Use projector to shard specified sequence sets to each cache writer, so that each writer knows which sequences it expects to see, and can buffer.  (e.g. for nodes(0..N), send each node sequences based on the (sequence mod N))  Each node could then do it's own buffering, and perform shared updates to an overall clock value

## Cache writer election, failover

Ideally we'd want any SG node to be able to act as a cache writer, and use a standard leader election approach to handle the scenario where an individual cache writer fails without a serious interruption to the cache processing.  This has a few additional requirements, beyond the leader election itself
* Cache writers coming online need to be able to register themselves with the projector, and define (or have defined for them by the projector) the set of keys they will be listening to
* Cache writers need to be able to identify the last checkpoint/snapshot written to the cache by the previous writer, and resume from that point
* Need to handle the scenario where the number of cache writers changes (and by extension the keyset for each of the cache writers may change)

## Push-based notification to Cache Readers

Instead of cache readers polling the channel clock data to manage notification, use Channel Cache DCP -> projector -> Cache Readers to monitor updates to the channel clocks.  Ideally we'd want cache readers to be able to modify their projector filter at runtime based on the the channels they need (with some latency built in - we don't want to be constantly dropping/adding channels as client _changes requests come in)



## Open issues/discussions

### One doc or multiple docs per channel in channel cache bucket
There have been discussions debating whether the representation of the channel cache in the memcached bucket should be a single document per channel (containing the cache contents), or multiple documents per channel. 

At this point the benefits of the multiple-document approach outweigh the benefits of the single-doc approach.

Benefits of single-doc-per-channel cache
* Simpler notification to readers (watch for updates to those docs)
 
Benefits of multiple-doc-per-channel cache
* Cache readers don't need to parse a single document to evaluate a 'get changes since sequence' operation.
* No contention on channel cache documents for high traffic channels, multiple cache writers
* No limit on cache size due to document size limit (1 MB for memcached bucket)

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
