We use a combination of tools to ensure that Hub-V2:
* Supports at least 150% of the current peak production load
* Ensure that all items are written from Spoke into S3
* Guarantee ordering for [Sequential Write Use Case](Sequential-Write-Use-Case)

### Load Testing
We use [Locust.io](http://locust.io/) to generate load and perform some verification
* [Locust Dev](http://hub-node-tester.cloud-east.dev:8089/)
* [Locust Int](http://hub-node-tester.cloud-east.staging:8089/)

The [locust file](https://github.com/flightstats/hubv2/blob/master/src/test/load/read-write.py) has tasks which:
* creates N channels
* each channel have payload byte size 300 * N^2
* write and immediately read an item 
* ...
