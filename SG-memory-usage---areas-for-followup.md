Initial thoughts on SG memory usage:




Channel cache
- array of 50-500 *LogEntry
- each LogEntry has:
```
  Sequence     uint64
  DocID        string
  RevID        string
  Flags        uint8
  TimeSaved    time.Time
  TimeReceived time.Time
  Channels     ChannelMap
```
Here ChannelMap is a map of channel names (string) to ChannelRemoval information:
