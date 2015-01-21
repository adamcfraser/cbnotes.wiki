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

### Handling client requests with compound sequences

When a client makes a _changes request with `since=low:high`, Sync Gateway will handle as if it were a request with `since=low`.  Even though the client may have previously received some values between low and high, we don't know what gaps may have existed in that range, and need to resend the entire set.  Sequences greater than the current missed[0] on the server will be sent as missed[0]:seqno.

### Finding `missed` values during continuous processing

When a `missed` value arrives, it should trigger new processing to push that value to any current continuous processes that have visibility to the value.  

Each time the continuous feed handling completes an iteration (see "how _changes works"), it updates the value it's using as 'low' in the compound key to the current missed[0] value.

The implementation will need to ensure that there isn't a race condition where the missed[0] gets pushed to the continuous feed at the same time a new iteration is rolling over, so that sequence numbers are sent with low=(the new missed[0]) before the filled value has been sent.

### Purging long-missing sequences from `missed`
We want to handle the case where a sequence is actually missing (and not just coming late on the feed).  This should be an infrequent scenario (such as SG crash while holding a sequence for update), so the timeout can be set suitably large that we can be sure the record is not still due to arrive on the feed.  

Store a timestamp in the `missed` set to represent when the sequence was added to the set.  Set up a new goroutine to remove entries from `missed` after the timeout has expired. Can review whether it makes sense to attempt retrieve the sequence using a view query before purging - I'm not sure whether there's a scenario where it doesn't appear on the feed but is still available from a view.

### Handling SG restart
Propose to store the `missed` set in memory only initially. On SG restart, it starts from the high sequence number for the server (from the _sync:seq document), and so the requests for older sequences would trigger a view request (as opposed to being read from the feed). If there's a potential scenario where periodic persistence of the `missed` set for a SG node is merited, that could be considered as a future enhancement.  It might make sense along with DCP support for snapshot/seqno persistence.

### Handling multiple SG nodes
It's possible that different SG nodes talking to the same CBS cluster would each have a different `missed` set.  This shouldn't be a problem - a client that jumps between SG nodes will just get different missed[0] values in their compound key if they switch between SG nodes. 

