```hcl
# ------------------------------------------------------------
# general settings
# ------------------------------------------------------------
# env bool
#     Used to specify the environment: prod, dev, qa, staging, etc.
#     This gets used as a dimension that is sent to repeaters
#
# debug bool
#     true sets logging level to debug
#
# interval_seconds int
#     How often to read metrics. Defaults to 30 seconds
#
# interval_read_config_seconds
#     How often to read the config file. Allows changing the config while running
#
# namespace string
#     Used to specify the top level namespace for things like cloudwatch.
#
# repeaters []string
#     aws logger
#
# gatherers []string
#     disk cpu free nodetool
#
# alarmers []string
#     aws email
# ------------------------------------------------------------
env="dev"
#debug = true
#interval_seconds = 30
#interval_read_config_seconds = 30
namespace = "MyCompanyCassandraCluster"
repeaters = ["aws"]
gatherers = ["disk", "cpu", "free", "nodetool"]
alarmers = ["aws"]

# ------------------------------------------------------------
# aws settings
#    only needed for dev, except "server_role"
#    local flag ONLY for dev
# ------------------------------------------------------------
# local bool
#     Used to ignore ec2 meta-data, for instance when running
#     locally or testing. Must set region, ec2_instance
#
# region string
#     If not set, uses aws current region from aws meta data for this instance.
#     Use for local testing
#
# ec2_instance_id string
#     If not set, uses aws instance id for this instance
#     Used for testing only???
#
# server_role string
#     Used to specify the role of the AMI instance.
#     examples: dcos-master consul-master dcos-agent cassandra-node
# ------------------------------------------------------------
aws {
    # local = true
    # region = "us-east-2"
    # ec2_instance_id = "ec2id-999"
    server_role = "cassandra-node"
}
```