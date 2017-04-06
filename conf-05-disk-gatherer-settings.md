```hcl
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
```