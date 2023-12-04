The US Army (and other organizations too) has what are called Immediate Action Drills (IAD). These involve a programmed sequence of actions performed in response to a predetermined trigger. So essentially, they are short tasks that can be performed in a variety of contexts. There might be any number of reasons to perform the task, but the IAD is always done the same way.  For example, when an M-16 misfires, a soldier can perform the IAD of SPORTS.  **S**lap - the magazine, **P**ull - the charging handle, **O**bserve - the chamber for obstructions, **R**elease - the charging handle, **T**ap - the forward assist, **S**queeze - the trigger.  In most situations, performing SPORTS is enough to correct the misfire.  SPORTS is something that is easy to remember and can be taught in less than 15 minutes, and it should be something that can be done without thinking about in a high-stress situation.

The same way that IADs are used in the military, they can be used for security teams.  There are an abundant amount of actions that might be needed during an incident and knowing how to do them quickly and correctly is important.

These IADs can be taught to any member of the security team from junior to very senior. Ideally, they can be taught very quickly and even possibly automated.

## Writing the procedure
The IAD procedure needs to be simple, concise, and easily understood.  If the procedure starts to get long, consider breaking the IAD up into multiple IADs.

## Considerations
The action needs to be well thought through.  It might need to be reviewed by IT or engineering teams if it falls into their scope.  Some things to consider are:
* What team will take the action?
* How do we contact the team doing the action? during business hours? after hours?
* What response time is expected?  during business hours? after hours?
* Who do we need permission from to make the change?
* Are there blackout/change freeze times?  Does this effect the procedure?
* Does anyone need to be notified of the change? (CISO, CIO, Eng director, etc)
* What information is needed to make the change? needed for the ticket?
* What follow up is needed?  (post-mortem, change pullback, security review, automation review, etc)
* Has the task ever been done before?  (eg - Could rotating a secret cause various unknown outages?)

If possible, include a scenario for each task. For example, "We might need to drop someone's VPN connection when ...".

Knowing these things and crafting the IAD procedure can save time, headaches, and maybe even your job.

## Timing
The day of the week, time of day, and even the speed that the action should to be performed needs to be thought about.  Write your procedure as if it needs to be performed in 2 days (routine), in 2 minutes (emergency during biz hours), and at midnight (emergency after hours).  It might be that some actions are not possible on the weekends.  That's important to know during an incident. 

## Side Effects
When performing an action, there are sometimes secondary effects that need to be considered.  For example, if an employee's password is compromised and is changed by a security or IT member, how will that employee know about the password change if they aren't able login to email or their messaging app?

## Test Assumptions
Just because you think an action will have a certain effect doesn't necessarily mean it will actually have that effect.  For example, if you assume that changing a user's password will disconnect them from the VPN, test out that theory before declaring that it will have that effect.

## Training
During an incident is not a great time to be doing something for the first time.

Security team's IADs need to be trained often, although they don't need to be trained all at once.  It's important that security members have the muscle memory of doing the action and the confidence that the action will work.  Training can be easily done during a brown-bag lunch session, and can be done by anyone on the team.  (This is a great way to for security members to get some leadership experience.)

It might seem daunting to try to train on all the IADs that your team might do.  To keep from getting overwhelmed, pick the top 10 IADs the the security team should know and train on these.  It's important that security members should know how to do routine actions without having to think about what to do, but if there's something that is rarely performed and a security member fumbles the action, it's probably something that is forgivable. 

## Examples
Some examples of IADs for security teams are:
* Block connections to an external IP address
* Block connections to a domain
* Sinkhole a domain
* Disable a user account
* Disable VDI access
* Drop a VPN connection
* Have a user change their password (communicate to the user w/o using email)
* Force a password reset
* Create an IOC in various tools
* Gather SIEM events for (legal) forensics use
* Delete an account for an employee who is leaving
* Change an account/userid for a current employee
* Disable an account
* Get a full memory dump
* Reimage a workstation
* Disconnect a computer from the wifi
* Disconnect a computer from the network
* Get remote access to a server
* Pull a server offline
* Find out if/when a user used the VPN (duration, bytes transferred, etc)
* Find out when an account logged into OWA/Service-Now/etc
* Find out the IP address of a host at a certain time
* Find out what commands were run on a server (via command line, powershell, SQL, etc)
* Find out what team/business org an employee is in
* Delete an email in a user's email account
* Get a copy of an email
* Delete a file on a server/share 
* Backup data (database, code base, etc)
* Get an endpoint agent on a host
* Terminate a Slack session
* Get info on IP address
* Find a laptop's owner
* Rotate cloud/app API token
* Terminate cloud/app session token

