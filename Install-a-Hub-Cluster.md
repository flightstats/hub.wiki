## Zookeeper

The hub requires an installation of [ZooKeeper](https://github.com/flightstats/hub/wiki/ZooKeeper-for-the-Hub)

## Load Balancer

The hub is designed to sit behind a load balancer.  We use [HAProxy](http://www.haproxy.org/)

## Cluster Timing

For correct operation, servers need time to be precise within the cluster (not necessarily accurate) https://github.com/flightstats/hub/wiki/Hub-NTP-Settings

## Hub Cluster

The minimum requirement for a cluster is two servers, which provides a single redundancy.

FlightStats typically uses 3 instances, so we always have a backup during rolling restarts.  This also means in a failure scenario, the load is still divided between two instances.

A cluster could be larger than 3 instances.  The hub would need to be modified for performance to scale linearly with larger clusters.

## Spoke disk

Spoke should have dedicated disk to provide reliable performance.  The disk needs to be sized for the cache time, which defaults to 60 minutes.  Spoke compresses payloads by default.

## Hub configuration

[Example config files](https://github.com/flightstats/hub/blob/master/cluster/) for hub, hazelcast and logback

## S3 Bucket

The hub requires the S3 bucket to be created ahead of time.
The S3 bucket name is `app.name`-`s3.environment` from hub.properties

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
