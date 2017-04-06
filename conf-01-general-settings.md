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
