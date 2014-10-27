Hub/zookeeper manual install Process

Install new hub env
-----------------
Blocker - hub users

in triforce/template_context, create a yaml for the new env
* modify zookeeper connection to aim at new zookeeper nodes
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
