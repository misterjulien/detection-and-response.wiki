Many of the ideas and all the quotes below come from Andrew Jaquith's book _Security Metrics - Replacing Fear, Uncertainty, and Doubt_. 

"Good metrics facilitate discussion, insight, and analysis ..."

# What makes a good metric?

A good metric should be: (p.22)
* **Consistently measured** - wihtout subjective criteria
* **Cheap to gather** - preferrably in an automated way
* **Expressed as a cardinal number or percentage** - not with qualitative labels like "high", "medium", and "low"
* **Expressed using at least one unit of measure** - such as "defects", "hours", or "dollars"

"The primary goal of metrics is to quantify data to facilitate insight." - Metrics shouldn't simply describe the past, but should help improve the future.

"Good metrics mean something to the person looking at them." - Don't just put numbers and charts in a slide, make them mean something.  Metrics should tell a story.  

Each metric should pass the "so what?" test - Describe to yourself the metric and then ask "so what, why does this metric matter?".  If it doesn't matter to you, it's not going to matter to the people you're presenting it to.  It's not bad to collect data on something that you haven't figured out how to use, just don't present that data until you're able to make it useful.

# Security Incident Metrics
One example of security incident metrics is from Mandiant, called DRAIN CVR (Detect, Review, Analyze, Identify, and Notify (DRAIN), Collect, Validate, and React (CVR)).  These metrics cover the time from when a security incident happens to the time the resource is made well again.  While I like that it breaks down the various actions in the incident, I think it's overly optimistic to think that you'll be able to consistently 

![image](https://github.com/misterjulien/detection-and-response/assets/1956879/202042b9-63f4-4589-860d-01a16ccf20a5)

***
# Examples of Security Metrics

**Baseline**

These can be used to give context to your security metrics. 

They sound easy enough to get, but can be difficult to get a precise number.  For example, your inventory system may have a list of laptops, but how many of those have accessed the corporate network or VPN in the week/30 days.  It might not be uncommon to see some laptops access the network that aren't in the inventory.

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





