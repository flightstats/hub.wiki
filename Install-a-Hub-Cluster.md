# Overview

[[https://github.com/flightstats/hub/blob/docs/cluster/Hub-Cluster.png|alt=Hub Cluster]]

A standard hub installation requires:

* A load balancer.  We use [HAProxy](http://www.haproxy.org/)
* A [ZooKeeper Cluster](https://github.com/flightstats/hub/wiki/ZooKeeper-for-the-Hub)
* At least 2 servers with local disk for the Hub

## Hub Servers

### Quantity

The minimum requirement for a cluster is two servers, which provides a single redundancy.

FlightStats typically uses 3 instances, so we always have a backup during rolling restarts.  This also means in a failure scenario, the load is still divided between two instances.

A cluster could be larger than 3 instances.  The hub would need to be modified for performance to scale linearly with larger clusters.

### Timing

For correct operation, servers need time to be precise within the cluster (not necessarily accurate) https://github.com/flightstats/hub/wiki/Hub-NTP-Settings

### Hub configuration

[Example config files](https://github.com/flightstats/hub/blob/master/cluster/) for the hub, logback and start script

### Spoke disk

Spoke should have dedicated disk to provide reliable performance.  The disk needs to be sized for the cache time, which defaults to 60 minutes.  Spoke compresses payloads by default.

### S3 Bucket

The hub requires it's S3 bucket to be created ahead of time.
The S3 bucket name is {app.name}-{app.environment}-{s3.environment} from hub.properties

## AWS credentials

If your cluster is running in EC2, the hub will automatically use the IAM roles to access S3 and Dynamo.
Otherwise, specify the location of your credentials with the property `aws.credentials`
`dynamo-prefix` is `app.name`-`app.environment`
The following are the permissions you need to set:

```
"Statement": [
    {
      "Sid": "Stmt1391722720000",
      "Effect": "Allow",
      "Action": [
        "s3:*"
      ],
      "Resource": [
        "arn:aws:s3:::<s3-bucket>/*"
      ]
    },
    {
      "Sid": "Stmt1391722763000",
      "Effect": "Allow",
      "Action": [
        "s3:*"
      ],
      "Resource": [
        "arn:aws:s3:::<s3-bucket>"
      ]
    },
    {
      "Sid": "Stmt1391722978000",
      "Effect": "Allow",
      "Action": [
        "dynamodb:*"
      ],
      "Resource": [
        "arn:aws:dynamodb:us-east-1:287482246495:table/<dynamo-prefix>-*"
      ]
    }
  ]
```
