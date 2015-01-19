### Change Cache

The change cache manages interaction between the server feed and the channel caches.  

On Sync Gateway startup, it sets an 'initialSequence' value to the current sequence number for the database (retrieved from the _sync:seq document using the DB's sequence allocator).  

When the feed processes a document, it sends it to `DocChanged` on the change cache, which: 
* Ignores any docs with sequences sent prior to startup (earlier than initialSequence).
*   
* Checks the channels on the doc, and sends an onChange to each channel

processEntry:
* The change cache maintains a map, receivedSeqs, of all sequences that have been received (a map of empty struct, indexed by seq id).  processEntry checks if the sequence has already been received, and if not, adds to this map.   
* buffers the sequences:
  * If the sequence is the expected next sequence, calls _addToCache.  Checks for next sequence in pendingLogs - if found, pops from queue and does _addToCache
  * If there are missing sequences, pushes to pendingLogs priority queue  
  * If there are more than 10000 (MaxChannelLogPendingCount) pending, it gives up and writes the oldest.
  * If it receives an out of order sequence that's later than the initial sequence, logs a warning to the Cache log channel and adds to cache

_addToCache(change):
* updates change cache's 'nextSequence' to change.sequence + 1
* for each channel, calls channelCache.addToCache





### Channel Caches
A channel cache stores a recent history of revisions seen on the feed in memory.

It defines a 