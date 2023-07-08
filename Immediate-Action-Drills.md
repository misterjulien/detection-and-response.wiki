# Immediate Action Drills for SOC Teams
The US Army (and other organizations too) has what are called Immediate Action Drills (IAD).  These involve a programmed sequence of actions performed in response to a predetermined trigger.  So essentially, they are short tasks that can be performed in a variety of contexts.  There might be any number of reasons to perform the task but the IAD is alway done the same way.

These IADs can be taught to any member of the security team from junior to very senior.  Ideally, they can be taught very quickly and even possibly automated.

### Some things to consider when creating IADs
* How urgent does the IAD need to be done?  In 2 days (routine)? In 2 minutes (emergency during business hours)? At midnight (emergency after hours)?
* What team will take the action?
* What response time is expected?  during business hours? after hours?
* Who do we need permission from to make the change?
* Are there blackout/change freeze times?  Does this effect the procedure?
* Does anyone need to be notified of the change? (CISO, CIO, Eng director, etc)
* What information is needed to make the change? needed for the ticket?
* What follow up is needed?  (post-mortem, change pullback, security review, automation review, etc)
* Side effects (eg - disabling an account won't necessarily drop a VPN session of that account or terminate a Slack session)
* Are logs, tickets, and/or notifications created when the automation is run.

If possible, include a scenario for each task.  For example, "We might need to drop someone's VPN connection when ...".

### Examples of IADs
* Block connections to external IP address
* Block connections to domain
* Sinkhole domain
* Disable user account
* Disable VDI access
* Drop VPN connection
* Have a user change their password (communicate to the user w/o using email)
* Rotate service account keys/tokens
* Force a password reset
* Create IOC in various tools
* Gather SIEM events for (legal) forensics use
* delete/disable an account for an employee who is leaving
* change an account/userid for a current employee
* disable an account
* Get a full memory dump
* reimage a workstation
* Disconnect a computer from the wifi
* Disconnect a computer from the network
* get remote access to a server
* pull a server offline
* find out if/when a user used the VPN (duration, bytes transferred, etc)
* find out when an account logged into OWA/Service-Now/etc
* find out the IP address of a host at a certain time
* find out what commands were run on a server (via command line, powershell, SQL, etc)
* find out what team/business org an employee is in
* Delete an email in a user's email account
* Get a copy of an email
* Delete a file on a server/share 
* Backup data (database, code base, etc)
* Get endpoint agent on a host
* Terminate Slack session
* Get info on IP address
* Find laptop owner
 