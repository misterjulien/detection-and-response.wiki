# Incident Tickets
Tickets are paperwork.  They're not the most fun thing to write.  Without them you can "move fast and break things", but good ticketing can supercharge your maturity.  They're useful for more than just compliance, audits, and metrics.

Tickets are usually created in a system like Jira or ServiceNow.  Although, if you're on a tight budget, Excel can be used, but it's fraught with dangers.  (Too easy to change data, too easy to entirely delete data or the entire spreadsheet, etc)  Ideally, you'd want the ticketing system to tie into automation, but that's a discussion for another place.

## Fields
In your ticket you'll want at least the following fields:
* **Status** - What status the alert/incident is in.
* **Category** - The type of security incident.
* **Owner** - The person who the ticket is assigned to.
* **Incident Start** - The date and time of when the bad thing happened (or started to happen).  This value isn't always known.
* **Analysis Start** - The date and time when the security team started working (triage, investigation, etc) the alert.  Ideally this should be when a person first started looking at the alert, rather than when the ticket was created. Sometimes tickets are auto-created and will sit a while before someone takes a look at the alert.
* **Resolution Time** - The date and time when the investigation ends (if nothing bad happened) or the time of resolution/return to normal (if something bad did happen).
* **Resolution** - The final determination of what the alert/incident is about. It's possible that more than one resolution could be used.  (eg - A workstation compromised leads to data loss.)  If that's the case, it's probably best to use what would be considered the most severe resolution.
* **Description** - The details of what happened within the incident, including what the security team member(s) did, and what other teams did (possible remediation, etc).

Optional fields (These might be useful for some metrics or business insight, but YMMV):
* **User/Device Affected** - The user and/or device name(s) (laptop, server, router, etc) that were affected by the incident.  
* **Location** - The location that the incident occurred. This could a physical location if it's something like a laptop, or a logical location if it's in the cloud.
* **Business Unit** - The team responsible for the resource.  This could help identify systemic problem areas in a business unit.  This could be broken down by SVP or VP's business unit.

Some of the fields I'm not real fond of are:
* **Severity** - If defined in simple terms Severity can work well.  Although, if you use a somewhat complex calculation like NIST SP 800-61 (functional impact, information impact, and recoverability), you might end up with essentially all alerts/incidents being a Low (for day-to-day incidents) or not knowing the actual severity until much later into the investigation.

Ideally, each field should be a dropdown, rather than text box (besides the Description field).  This makes it easy for security team members to select the field values available rather than trying to remember all the various choices.  It also makes gathering ticket data for metrics so much easier. 

If possible, create some logic in the ticket that helps validate that the correct field value is being used.  For example, only tickets categorized as "Email" should be able to have a resolution value of "Email - Malicious".

## Status
I've found that a handful of simple status codes is the easiest to work with.  Pretty much something like **New**, **In Progress**, **Blocked**, and **Closed**.  It's not necessarily bad to add other statuses, but you'll want to make sure that they're useful and understood by those who assign the status.  For example, I've seen teams use **Resolved** along with **Closed**, but unless well-defined and understood, they could get used interchangeablely and it becomes a distinction without a difference.  I've also seen teams (well, in this case it was the ServiceNow app) use the IR stages in NIST SP 800-61 (preparation, detection, analysis, containment, eradication, recovery, post-incident), which is good for creating processes in Visio, but not as good for ticket status.  I've found that a lot of times containment, eradication, and recovery are rolled into one a single task, so again there's not a practical distinction.

## Categories
There are a couple industry standard incident categories that get talked about a lot, but I prefer to steer clear of them.  [NIST SP 800-61](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r2.pdf) has External/Removable media, Attrition, Web, Email, etc (which I find that an incident could easily fit in multiple of these categories) and [FIRST](https://www.first.org/resources/guides/csirt_case_classification.html) has Denial of Service, Forensics, Compromised Information, Unlawful Activity, Internal Hacking, External Hacking, Malware, etc (where only a few categories would be used for most incidents).

I like to categorize incidents (mostly) based on the component affected.  I find that it's less prone to mis-categorization.  These are some of the categories and examples I find work best.
* **Access**
    * Sailpoint/Okta/AD requests
* **Account**
    * Account compromise
    * Account lockout
    * Brute Force Attack
    * HSM key exported
    * AWS/Azure/GCP - New Service Account Key Created
    * New Account for Splunk Found
    * Prod GCE access changed in Okta
    * Service Account Permissions Changed
    * Okta Admin Permissions Granted
    * Okta MFA Bypass
    * JAMF Admin/SuperAdmin Group Change
    * New Service Account Created Without Admin
* **Configuration**
  * Policy Or Configuration Change
  * AWS/Azure/GCP - Firewall Tag Added
  * App sign-in policy changed
* **Customer**
  * Fraud with customer’s account
* **Data Exposure**
  * Exposed PII
  * Confidential Data Leakage
* **Email**
  * Reported potential phishing email
* **Endpoint Alert**
  * CrowdStrike alert
  * Cisco Firepower alert
  * FireEye Nx
  * Adware
* **External Request (Other Org/ISP)**
  * Any request from an entity external to the company
* **Internal Request (HR/Legal)**
  * Request from HR or Legal to investigate something
* **Policy**
  * VPN connection from non-approved Location
  * Production cloud break glass access
  * Emergency break-glass VPN activity
* **Security Event - Misc**
  * Any security event that does not fit in these Types.
* **Stolen/Lost Device**
  * Stolen laptop
  * Lost laptop

There are times where security team members will do more than just work alerts/incidents.  Here are some non-incident security categories and examples:
* **Hunting** 
  * Hunting activity
* **Security Threat Intelligence** 
  * Investigating something based on new intel
  * Creating a new detection rule/correlation search/etc
* **SIEM Alert Rule** 
  * Index not receiving data
* **Security Test**
  * Phishing Exercise
  * Pentest
  * Red Team testing out something

There are times when, for better or worse, security team members will do non-incident, non-security related work.  This might be something like password lockout details or finding some bit of information in logs (after-all, we are really good at looking through logs). 

Note 1: Be careful naming your categories.  For example, my team once had a category of "Investigation" for when Legal/HR wanted us to gather information for their investigation.  This category turned into a catch-all, since practically every alert requires "investigation".
Note 2: It's important to remember (probably not too difficult for security team members, but maybe so for senior management) that even though category values can sound like something bad happened (eg - phishing, virus/malware, PII leakage), they're simply just a bucket for the alert, not an outcome description.

## Resolution
Many of these resolutions are from the work of [Desiree Sacher](https://dl.acm.org/doi/fullHtml/10.1145/3370084).

* **Acceptable Action - Announced** - The action that caused to the detection to trigger was properly "announced", usually through means of a ticket or sending a message to the security team.  It's possible that these could get automated away if there was some logic between the SIEM and ticketing/communication system.
* **Acceptable Action - Unannounced** - The action that caused to the detection to trigger was not "announced".  This could be from another team troubleshooting an issue, for example.  Or a ticket was not made for work that should have had a ticket.  Some of these would become "Acceptable Action - Announced" is proper tickets or communication was made beforehand.
* **Blocked by Security Control** -  Any event where malicious activity was correctly identified by one security sensor but blocked by a security control (eg - WAF, software patch, etc). 
* **Compromise** - Actual compromised asset which required a response from IR team and remediation action.
* **Duplicate** - A ticket already exists for this alert.
* **Email - Legit** - A reported email that was determined to be a legitimate email.
* **Email - Spam/Marketing** - A reported email that was determined to be spam or marketing.
* **Email - Malicious** - A reported email that was determined to be malicious.
* **Error - Detection Logic** - Errors in detection/search logic flagged something that was not a compromise event.
* **Error - Detection Sensor** - One of our security tools (SIEM, EDR, etc) has flagged something that was not a compromise event.
* **Error - IOC Pattern** - Error in internal or external threat feeds.  For example, IP address used for multiple legitimate uses but flagged as C2
* **Exercise/Network Defense Testing** - Known/planned testing of content (new, tuning, or other tool testing).  Reserved exclusively for internal security team member’s activity. (eg - Red Team, pen tests, etc)
* **Lack of Information** - Any time when an alert has fired and, after careful analysis, it cannot be determined that anything malicious has occurred.  Use this when Detection Sensor Error, SIEM Configuration Error, and IOC Pattern Error have been ruled out.  As much as we don't like it, sometimes we just don't know what caused the action and we can't put more resources towards investigating it.
* **Non-Incident - Information Provided** - Any situation where work is performed for someone or another team and the security team provides feedback/information, but the work is not related to a security issue.
* **Non-Incident - N/A** - Any situation where a ticket is created and does not fit in any of the above outcomes.  If you get enough of these, you might want to create another resolution.
* **Policy Violation** - Action that is not a compromise event, but is in violation of company policy.  It could also be improper usage behavior. 
* **Reconnaissance** - This is any kind of scanning activity that is not from internal security teams.


## Description
The Description field contains the who, what, when, where, why, and how of the investigation.  I'm of the opinion that every ticket, no matter how small, should have some details in the Description field.  I've seen tickets (from other teams and my own) where there were no details, but the ticket was closed.  In this case, I'm left to guess that maybe the ticket was worked and there was nothing to the alert, or maybe someone shammed out and just closed the ticket without working it.

I think ideally, this field should have actions taken and artifacts found in it so that it supports the final conclusion.  This could be as simple as "found nothing suspicious in running processes, didn't find anything suspicious the usual autoruns, network traffic around the time of the alert only had benign traffic; based on the above, closing as non-malicious activity" (assuming the team knows what "the usual autoruns" are, otherwise they should be spelled out) or "sending email domain looks similar the companies domain, the link in the email lead to a login landing page that spoofed the companies login; the email is malicious, taking the following actions ...".  And even better details would be screenshots or text output of the commands run (eg - copy/paste the output of the "reg query" results when looking at Windows Registry currentversion/run keys).

If security team members have a hard time remembering what details to put in the Description, it can help to have a note the gets included in the ticket when created.  The note could be different depending what the ticket category is.  (eg - for a reported email, "to, from, reply-to, subject, body summary, list of links, description of any attachments)

Note 1: Don't paste text and screenshots without giving context of why the text or screenshot is there.  Context is king.
Note 2: If the ticket has Comment fields, the Description might only contain the initial details of what triggered the alert.  And the Comment field would contain details of the investigation as it unfolds.

## Metrics
Tickets for the sake of creating tickets is pointless, but one very good use of them is in metrics.  Creating metrics around security incidents is a good way to provide visibility into what is happening security-wise within the company.  If you're able to show the kinds of attacks that the company is facing or the security risks the company is exposed to, it's much easier to show the worth of your team to leadership. Check out the Metrics page for examples of metrics and metrics best practices.
 

## Problems/Opportunities:
Additional thoughts around ticketing:
* **Make sure fields get filled out and filled out correctly** - It can be easy for a security team member to fudge tickets and randomly assign values to fields if they perceive that creating tickets is a waste of time.  Ideally, the value of ticketing should be explained to all security team members (more than once) and ticket QA should be done by a team leader on a regular basis.  I can attest that it's easy to skip out on ticket QA, assuming that everyone is filling out tickets correctly.  I've found that it's best to drive this with a business and security culture rather than constantly reminding them to fill out tickets correctly.   
* **Tickets for non-incident/non-alert stuff** - It can be easy to only create tickets for security alerts, and all other work gets done without them.  My experience has been that a lot of work get's done that management knows nothing about because someone from another team has a "real quick request" or internally someone takes the iniative to fix something.  Ideally, all work should be related to a ticket and any actions taken should be documented in it.  While this can slow things down a little, it allows leadership to have visibility in what's happening.  And having visibility makes it easier to do things like request more head count and prioritize work.  That said, I'm not opposed to answering a quick question from another team as needed.
* **Alert Queue vs Ticket Queue** - Everything I've described above is with the thought one alert gets one ticket.  In reality it's possible that multiple alerts are related to the same security situation (eg - mass phishing emails).  One solution I've seen to this (in ServiceNow Security Incident Response) is to have alerts (and security requests) go into an Alert Queue rather than generate a ticket for each alert.  In this case, security team members would take the next alert in the queue, create a ticket, and work the alert.  If an alert is related to a ticket already opened, it would simply get added to the ticket rather than have another ticket created.  (And you'd want to make alert-to-ticket conversion as simple as possible if it's going to be done manually.)  Doing it this way you're less likely to have duplicate tickets for the same security situation.  One drawback though is that it's an extra step that needs to be done and could be seen as superflous if the vast majority of the time there's only one alert per ticket.
* **User reported emails as non-incident work** - Would user reported emails (ie - phishing) fall into the "non-incident security work" category? Afterall, the email is simply a risk, and only becomes an incident if someone clicks the links, opens the attachment, etc.  Although, does it really matter?  Something to ponder.

 
