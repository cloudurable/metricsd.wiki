```hcl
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
```