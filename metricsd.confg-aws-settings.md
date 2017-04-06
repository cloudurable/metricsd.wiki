```hcl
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