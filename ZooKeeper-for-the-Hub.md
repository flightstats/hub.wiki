The Hub requires a [ZooKeeper](http://zookeeper.apache.org/) installation to run.
We recommend that your run zookeeper in a separate process, as described in the [Admin Guide](http://zookeeper.apache.org/doc/trunk/zookeeperAdmin.html#sc_zkMulitServerSetup)

For running on your local machine, the hub supports using an in-process ZooKeeper by default with the property `runSingleZookeeperInternally=singleNode` in 
[hub.properties](https://github.com/flightstats/hub/blob/master/src/main/resources/hub.properties)

