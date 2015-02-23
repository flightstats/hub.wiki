We are reworking the replication api to allow per channel modifications to replication, aka no more having to modify the entire list of channels being replicated for a domain.

So instead of adding a single channel like:
```
curl -i -X PUT --header "Content-type: application/json"  --data '{ "historicalDays" : 0, "excludeExcept" : [ "positionAsdiRaw", "new_channel" ] }'  http://hub-v2.svc.dev/replication/hub.svc.prod
```

You can add a new channel like:
```
curl -i -X PUT --header "Content-type: application/json" http://hub-v2.svc.dev/replication/hub.svc.prod/new_channel
```

You can also use GET and DELETE on the url to get status and stop replication
http://hub-v2.svc.dev/replication/hub.svc.prod/new_channel

We'd like to remove the bulk modification and status interface, and replace it with links to the per channel information.

We are also wondering whether the concept of `historicalDays` is still useful.  
Without historicalDays, replication of a channel will start with next item added to the source channel.  If the channel being replicated already exists, replication pick up from the last replicated item in the channel, up to a 24 hours ago.
