## Non-continuous case

* Request comes in with a `since` value
* Gets the set of channels associated with the user making the request.  For each channel, calls the channel cache to get an ordered list of sequences since `since`. [Channel cache](https://github.com/adamcfraser/cbnotes/wiki/Change-Cache-and-Channel-Caches#channel-caches) will run a view query if needed.   
* Works the ordered channel lists to serve revisions in sequence, and avoid duplicates.
