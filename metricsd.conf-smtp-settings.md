```hcl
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
```