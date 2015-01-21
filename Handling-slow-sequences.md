We want the Sync Gateway to be able to better adapt to a particular slow sequence number.  Currently we're buffering all sequence numbers, and will block any updates past that sequence number until it shows up on the feed.  

Chris proposed a composite sequence number approach, where incoming _changes requests could spawn two processes - a 'fast feed' that returned sequences as they show up on the tap feed, and a buffered feed that would fill any gaps.

This conceptual approach doesn't align well with the current feed handling by the SG.We don't spawn new TAP/DCP feeds per incoming request - we just have a single instance of the TAP feed which is used to populate the channel caches.  Incoming requests are then served from the caches (with backfilling by view when needed)

The following proposal tries to follow the spirit of Chris's proposal, with some tweaks to have it work with the channel caches.

## Proposal

Use the existing buffered feed, but lower the timeout for missing sequence number.  When the timeout is reached, instead of skipping the sequence, track the missed sequence numbers in an ordered set (`missed`).  When sending sequence numbers to the client, send as a compound sequence number `missed[0]:seqno`.  

When an old sequence number shows up on the feed, check whether that sequence is present in the `missed` set.  If so,
* remove it from missed
* send the incoming sequence for processing by the channel caches
  * the channel cache will keep it if it's greater than `validFrom` for the cache.  

### Purging long-missing sequences from `missed`
We want to handle the case where a sequence is actually missing (and not just coming late on the feed).  This should be an infrequent scenario (such as SG crash while holding a sequence for update), so the timeout can be set suitably large that we can be sure the record is not still due to arrive on the feed.  

Store a timestamp in the `missed` set to represent when the sequence was added to the set.  Set up a new goroutine to remove entries from `missed` after the timeout has expired. Can review whether it makes sense to attempt retrieve the sequence using a view query before purging - I'm not sure whether there's a scenario where it doesn't appear on the feed but is still available from a view.

### Handling SG restart
Propose to store the `missed` set in memory only initially. On SG restart, it starts from the high sequence number for the server (from the _sync:seq document), and so the requests for older sequences would trigger a view request (as opposed to being read from the feed). If there's a potential scenario where periodic persistence of the `missed` set for a SG node is merited, that could be considered as a future enhancement.  It might make sense along with DCP support for snapshot/seqno persistence.

### Handling multiple SG nodes
It's possible that different SG nodes talking to the same CBS cluster would each have a different `missed` set. 

