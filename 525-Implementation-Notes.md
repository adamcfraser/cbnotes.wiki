### Usages of sequence_id.Before()

We've modified the sequence_id.Before() calculation to use LowSeq instead of Seq when LowSeq is present.  Validated that this is the correct usage for the existing usages of Before:

changes.go.193: Checks whether the incoming Since value used for retrieval from the channel caches is earlier than the sequence the user was added to the channel (seqAddedAt).  If so, sends all of the channel to the user.  If Since has LowSeq set lower than seqAddedAt, it makes sense to send the whole channel (we might not have seen the doc that added them the last time around)

 
  

