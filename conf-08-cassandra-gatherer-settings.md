```hcl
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