```hcl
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
```