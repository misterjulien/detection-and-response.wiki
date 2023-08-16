There's a lot that can be said about metrics, so these are the highlights about metrics that I find interesting and think are the most helpful in creating a metrics program.  Many of the ideas and all the quotes below come from Andrew Jaquith's book _Security Metrics - Replacing Fear, Uncertainty, and Doubt_. 

"Good metrics facilitate discussion, insight, and analysis ..."

# What makes a good metric?

A good metric should be: (p.22)
* **Consistently measured** - without subjective criteria; if you ask two different people to measure something, ideally you should get the same answer
* **Cheap to gather** - preferrably in an automated way; if you have to manually pull data from somewhere and put it in a spreadsheet, then it's not "cheap"
* **Expressed as a cardinal number or percentage** - not with qualitative labels like "high", "medium", and "low"
* **Expressed using at least one unit of measure** - such as "defects", "hours", or "dollars"

"The primary goal of metrics is to quantify data to facilitate insight." - Metrics shouldn't simply describe the past, but should help improve the future.

"Good metrics mean something to the person looking at them." - Don't just put numbers and charts in a slide, make them mean something.  Metrics should tell a story. It's also helpful to report the same metrics on a regular basis (obviously with updated numbers).  If you continuously change the metrics you're showing, it can look like you're hiding something or that you don't know what you're doing. 

Each metric should pass the "so what?" test - Describe to yourself the metric and then ask "so what, why does this metric matter?".  If it doesn't matter to you, it's not going to matter to the people you're presenting it to.  It's not bad to collect data on something that you haven't figured out how to use, just don't present that data until you're able to make it useful.

# Security Incident Metrics
One example of security incident metrics is from Mandiant, called DRAIN CVR (Detect, Review, Analyze, Identify, and Notify (DRAIN), Collect, Validate, and React (CVR)).  These metrics cover the time from when a security incident happens to the time the resource is made well again.  While I like that it breaks down the various actions in the incident, I think it's overly optimistic to think that you'll be able to consistently get the times of each of the actions and not all actions fit so neatly in real life.  For example, it's doubtful that the security team member is going to note the time where they went from "review" to "analyze".  And the "identify" and "collect" actions are essentially just things that happen during "analyze". 

![image](https://github.com/misterjulien/detection-and-response/assets/1956879/202042b9-63f4-4589-860d-01a16ccf20a5)

Not all hope is lost though.  I do think that MTTD, MTTA, and MTTR can be useful and are less ambiguous.
* **MTTD** (Detect) - This is the time from when the bad thing started, until it was first looked at by a human.  Exec's love to ask, "Do we know when this started?" or "Why did it take so long for us to see this?".  That fact that an exec is interested in this detail, makes it interesting to us.  And if you're able to compare your detect time with the incident in question against previous incidents, you might have a better answer for the time it took to see it.  One caveat to this metric is that it can be difficult to determine.  It's not always known when the bad thing started.  For example, the attacker might have timestomped the logs or the logs rolled before anyone was able to look at the logs.  

* **MTTA** (Analyze) - The time from when a human first looked at the alert to the time action was first taken to start remediation.  (This is assuming that all analysis is complete before remediation takes place.)  I say "when a human first looked" because it's possible that a ticket was generated when the alert triggered and sat for hours (or days) until someone was able to get to it.  To generate this metric, it might just be a matter of looking at when the ticket was created (if created manually) or when it was first assigned to someone, and then see when the ticket assignment changed to another team member (for remediation, containment, etc).

* **MTTR** (Resolution) - The time from when a human first looked at the alert to the time the incident is fully resolved.  This can include not just remediation time, but also the time it takes to write the incident report.  I go so far as to include things after the remediation (like documentation), because if the security team member is still occupied with the incident, then they're not able to look at other alerts or incidents.  To generate this, look at the time the ticket was opened until it was closed.


# More Security Metrics

These are more metrics that you can use to get a fuller picture of how security it doing.  Not all of these metrics will be useful in every context, but they can give you ideas about what other metrics you may want to gather.

**Baseline**

While the metrics aren't security related by themselves, these can be used to give context to your security metrics. 

They sound easy enough to get, but can be difficult to get a precise number sometimes.  For example, your inventory system may have a list of laptops, but how many of those have accessed the corporate network or VPN in the week/30 days.  It might not be uncommon to see some laptops access the network that aren't in the inventory.

* Number of user accounts
* Number of service accounts
* Number of user endpoints/laptops
* Number of servers/cloud instances

**How does <Company> IT Security compare to its peers?**
* % of IT budget spent on cyber-security related activities

**Is <Company> IT Security staffing level adequate?**
* Average number of projects/person
* Average number of tools/engineer
* Average number of on-call hours per IR analyst/month
* Average incident analysis time per incident per analyst/month
* % of engineer time on reactive (break/fix) vs proactive (patching, upgrading, etc)

**How quickly can <Company> IT respond to server/application vulnerabilities?**
* Mean Time To Patch (MTTP)/Patch Latency
  * CVSS V3 Rating - Critical
  * CVSS V3 Rating - High
  * CVSS V3 Rating - Medium
  * CVSS V3 Rating - Low
* Mean Time to Complete Changes
* Number of emergency requests/month

**How quickly can <Company> IT respond to security incidents?**
* MTTR (Remediate) for workstations
* MTTR (Remediate) for suspicious emails
* Results of tabletop exercises
* Results of detecting red team exercises
* Report rate for phishing exercise
* % of workstations with EDR
* % of servers with EDR
  * Each cloud account
  * Each Ops environment
  * Each IT environment
  * Other
* Trends of the above
* % of major incidents with post-incident RCA
  * Number of systems with no visibility (logging)
  * Workstations (Macs, Windows, etc)
  * Servers
  * Applications
  * Crown jewels
  * Cloud

**How protected are <Company> IT systems?**
* Patch levels (see below)
* Password strength
  * Number of servers with default passwords
  * Number of applications with default passwords
  * Number of network devices with default passwords
  * % passwords that can be cracked in 24 hours
    * Per BU, office location, etc
  * Number privileged accounts with weak/default passwords
* % of systems (servers/applications/etc) with MFA authentication
* Number of security related exemptions
 
**What is the likelihood of future:**
* **Workstation compromise**
  * % of workstations compromised/month
  * Trend of workstation compromise/month
  * Workstation patch level %
  * Windows 
  * OS X
  * Linux
  * In different office locations
  * Mean Time To Patch (MTTP)/Patch Latency
  * Number of vulnerabilities that have known active exploits against them
  * Click rate for phishing exercise

* **Server compromise**
  * Number of servers compromised/month
  * Trend of server compromise/month
  * Server patch level %
    * Windows Server 2008
    * Windows Server 2012
    * Windows Server 2016
    * Linux
    * Labs, DMZ, Corp,etc
  * Number of vulnerabilities that have known active exploits against them
  * Mean Time To Patch (MTTP)/Patch Latency
    * CVSS V3 Rating - Critical
    * CVSS V3 Rating - High
    * CVSS V3 Rating - Medium
    * CVSS V3 Rating - Low
* **DDoS**
* **Insider Threat**
  * Average volume of outbound email (MB)/week
  * Average number of outbound emails/week
  * Number of DLP alerts





