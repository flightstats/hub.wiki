# Hub-V2 & Zookeeper Manual Install Process

## Request new instances from IT
### Hub Instances
* typically 3 instances
* HVM or PV (tbd)
* m3.medium or c3.large (tbd)
* 100GB attached EBS SSD volume mounted at /ebs
* hub user
* IAM roles for items in S3, DynamoDB and Triforce builds

### ZooKeeper Cluster
* existing cluster may be re-used across dev or staging
* minimum 3 instances, must be odd number
* HVM or PV (tbd)
* m3.medium (m1.small in dev)
* 15GB attached EBS SSD volume mounted at /ebs
* IAM roles for Triforce builds

## Hub configuration
in hubv2/triforce/template_context, create a new <env>.yaml file 
* modify zookeeper connection to aim at new or existing zookeeper nodes
* modify cluster_hosts
* bin/start.sh modify environment
* change s3 environment to aim at (env)-east1.flightstats.com
* above bucket needs to be creeated

in triforce/templates
* newrelic.yml.jinja create new application environment
* environment name in template_context needs to match env name in newrelic

TODO:
Add the environment to Jenkins parameter for deploy
Try deploy via Jenkins
Create S3 bucket

Install zoo keeper
------------------
switch to ubuntu user
sudu su - ubuntu
copy zookeeper-3.4.5.tar.gz to host
extract the tar
symlink
ln -s zookeeper-3.4.5 zookeeper

create new config aiming at the config for this env
- see zookeeper/dev etc
copy hub/zookeeper/conf to zookeeper/conf

Ensure we have a ebs volume for snapshots and logs.

TODO:
start zookeeper
	~/zookeeper/bin/zkServer.sh start

verify logs for leader


Test Loadbalancer for hub-int.svc.staging

Point the existing Staging Jenkins jobs to point at hub-int
