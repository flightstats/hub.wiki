For cases where read ordering are not required to be exactly the same as write order (otherwise see **[Sequential Write Use Case](Hub-V2-Sequential-Write-Use-Case)**),  the requirement is that read order should be consistent.  That is, once a consumer reads data from the channel, subsequent reads of the same items at a later date will be in the same order.

### Caveat:
For ordering to be consistent over time, the consumer will need to read at a yet to be determined lag from "now".
