### Change Cache

The change cache manages interaction between the server feed and the channel caches.  Whenever the feed receives a document, it gets routed to the Change Cache.  The Change Cache does sequence buffering, and routes the document through to the appropriate Channel Caches.

On Sync Gateway startup, it sets the `initialSequence` for the Change Cache to the current sequence number for the database (retrieved from the _sync:seq document using the DB's sequence allocator).  Any incoming documents with sequences earlier than initialSequence will be ignored. This should prevent issues with missing sequence numbers on SG restart - it only cares about documents that are written after the sync gateway starts.

For each document on the feed, it calls processEntry:
* The change cache maintains a map, receivedSeqs, of all sequences that have been received (a map of empty struct, indexed by seq id).  processEntry checks if the sequence has already been received, and if not, adds to this map.   
* buffers the sequences:
  * If the sequence is the expected next sequence, calls _addToCache, then checks whether the next sequence(s) have been buffered in pendingLogs - if so, pops from queue and does _addToCache for each
  * If it's not the next expected sequences, pushes to pendingLogs priority queue  
  * If there are more than 10000 (MaxChannelLogPendingCount) pending, it gives up and writes the oldest.
  * If it receives an earlier sequence (< nextSequence) that's later than the initial sequence, logs a warning to the Cache log channel and adds to cache

Has a periodic cleanup function that looks for documents that have been in the pendingLogs cache too long (MaxChannelLogPendingWaitTime), in case the feed has gone quiet. 


_addToCache(change):
* unless it's an old seq, updates change cache's 'nextSequence' to change.sequence + 1
* for each channel, calls channelCache.addToCache



### Channel Caches
A channel cache stores a recent history of revisions seen on the feed in memory.

It defines a 