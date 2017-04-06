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

# ------------------------------------------------------------
# smtp settings
#     only necessary if using email features such as email alarmer
# ------------------------------------------------------------
# host
#     hostname of smtp server
#
# port
#     port i.e 25, 465
#
# username
#     account username, might be the same as from_address
#
# password
#     account password
#
# from_address
#     from email address / also reply address
#
# ignore_cert
#     if your smtp server doesn't have a full cert, set this to true
# ------------------------------------------------------------
smtp {
	host ="mail.mydomain.com"
	port = 465
	username = "donotreply@mydomain.com"
	password = "d0n0treply"
	from_address ="donotreply@mydomain.com"
	ignore_cert = false
}

# ------------------------------------------------------------
# aws alarmer settings
# ------------------------------------------------------------
#
# disk_alarm_arns string
#     the aws arns value of who to notify for a disk alarm
#     not required, cloudwatch alarm is not required to notify anyone
# ------------------------------------------------------------
aws_alarmer {
    disk_alarm_arns = "arn:aws:sns:us-east-2:111122223333:DSKALRM"
}

# ------------------------------------------------------------
# email alarmer settings
# ------------------------------------------------------------
#
# resend_interval_seconds string
#     how often to RE-SEND an alarm email once the first has been sent
#     -1 for never resend
#     not supplied or 0 defaults to 300 seconds (5 minutes)
#     3600 (1 hour) is the maximum interval
#
# disk_alarm_tos []string
#     list of email addresses to send to
# ------------------------------------------------------------
email_alarmer {
    resend_interval_seconds = 600
    disk_alarm_tos = ["my.app.disk.alarm@mycompany.com", "cto@mycompany.com"]
}

# ------------------------------------------------------------
# disk gatherer settings
# ------------------------------------------------------------
# command string
#     default: /usr/bin/df
#     darwin example:  /bin/df
#
# file_systems []string
#     Only local file systems are checked.
#     This setting filters which file systems to include in metrics
#     default: ["/dev/*"]
#
# fields []string
#     what fields to output
#     fields: total        - number of 1K bytes on the disk
#             used         - number of 1K bytes used on the disk
#             available    - number of 1K bytes available on the disk
#             usedpct      - percentage of bytes used on the disk (calculated)
#             availablepct - percentage of bytes available on the disk (calculated)
#             capacitypct  - percentage of bytes available on the disk (reported)
#             mount        - where the file system is mounted
#     default: ["usedpct"]
#
# alarm_threshold int
#     if used percent is more than this number, send an alarm
#     value <= 0 or > 100 mean never alarm
#     default: 101
# ------------------------------------------------------------
disk {
    #command = "/usr/mybin/df"
    #file_systems = ["/dev/*", "udev"]
    #fields = ["total", "used", "available", "usedpct", "availablepct", "mount"]
    #alarm_threshold = 75
}

# ------------------------------------------------------------
# cpu gatherer settings
# ------------------------------------------------------------
# proc_stat string
#     Used to specify /proc/stat or absolute file
#     default:        /proc/stat
#     darwin example: /home/superman/gohome/src/github.com/cloudurable/metricsd/test/test-data/proc/stat
#
# report_zeros bool
#     default: false
# ------------------------------------------------------------
cpu {
    #proc_stat = "/proc/stat"
    #report_zeros = true
}

# ------------------------------------------------------------
# free gatherer settings
# ------------------------------------------------------------
# command string
#     default:        /usr/bin/free
#     darwin example: /usr/local/bin/free
# ------------------------------------------------------------
free {
    #command = "/usr/mybin/free"
}

# ------------------------------------------------------------
# cassandra gatherer settings
# ------------------------------------------------------------
# cqlsh_command string
#   default:        /usr/bin/cqlsh
#
# nodetool_command string
#   default:        /usr/bin/nodetool
#   darwin example: /usr/local/bin/nodetool
#
# nodetool_functions []string    : required when nodetool will run
#    specify nodetool_functions as array
#      functions: cfstats compactionstats gcstats netstats tpstats getlogginglevels proxyhistograms listsnapshots, statuses
# ------------------------------------------------------------
cassandra {
    #cqlsh_command = "/usr/bin/cqlsh"
    #nodetool_command = "/usr/bin/nodetool"
    #nodetool_functions = ["tpstats", "gcstats"]
}
```