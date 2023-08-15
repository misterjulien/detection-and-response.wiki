Many of the ideas below come from Andrew Jaquith's book _Security Metrics - Replacing Fear, Uncertainty, and Doubt_

"Good metrics facilitate discussion, insight, and analysis ..."

***
# Thoughts on Metrics

Characteristics of Company Operations Key Indicators:
* Incorporate measures of time or money
* Are well understood across the company
* Are well understood across industries and are consistently measured
* Are calculated mechanically

Security leaders should be able to answer:
* Is my security better this year?
* What am I getting my security dollars?
* How do I compare with my peers?

***

In an ideal world, cyber security should:
* Use terms that are clear to everyone in the industry.
* Create a set key industry standard metrics to measure basic security.  For example, warehouse turns per year for logistics.
  * I'm not entirely sure what these should be, but I would think they'd be something similar to what a fire department or police station might use.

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





