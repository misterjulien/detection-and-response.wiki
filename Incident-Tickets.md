# Incident Tickets
Tickets are paperwork.  They're no fun to write.  Without them you can "move fast and break things", but good ticketing can help you get to that next level of maturity.  They're useful for compliance, audits, metrics, and more.

Tickets are usually created in a system like Jira or ServiceNow.  Although, if you're on a tight budget, Excel can be used, but it's fraught with dangers.  (Too easy to change data, too easy to entirely delete data or the entire spreadsheet, etc)  Ideally, you'd want the ticketing system to tie into automation, but that's a discussion for another place.

## Fields
In your ticket you'll want at least the following fields:
* **Status** - What status the alert/incident is in.
* **Category** - The type of security incident.
* **Owner** - The person who the ticket is assigned to.
* **Incident Start** - The date and time of when the bad thing happened (or started to happen).  This value isn't always known.
* **Analysis Start** - The date and time when the security team started working (triage, investigation, etc) the alert.
* **Resolution Time** - The date and time when the investigation ends (if nothing bad happened) or the time of resolution/return to normal (if something bad did happen).
* **Resolution** - The final determination of what the alert/incident is about. It's possible that more than one resolution could be used.  (eg - A workstation compromised leads to data loss.)  
* **Description** - The details of what happened within the incident, including what the security did, and what other teams dids (possible remediation, etc)

Optional fields (These might be useful for some metrics or business insight, but YMMV):
* **User/Device Affected** - The user and/or device name(s) (laptop, server, router, etc) that were affected by the incident.  
* **Location** - The location that the incident occurred. This could a physical location if it's something like a laptop, or a logical location if it's in the cloud.

Some of the fields I'm not real fond of are:
* **Severity** - This can easily become too arbitrary depending on who determines the severity levels.  If you calculate the severity based on NIST SP 800-61 (functional impact, information impact, and recoverability), you might end up with essentially all alerts/incidents being a Low (for day-to-day incidents) or not knowing the actual severity until much later into the investigation.

## Status
I've found that a handful of simple status codes is the easiest to work with.  Pretty much something like **New**, **In Progress**, **Blocked**, and **Closed**.  It's not necessarily bad to add other statuses, but you'll want to make sure that they're useful and understood by those who assign the status.  For example, I've seen teams use **Resolved** along with **Closed**, but unless well-defined and understood, they could get used interchangeablely and it becomes a distinction without a difference.  I've also seen teams (well, in this case it was the ServiceNow app) use the IR stages in NIST SP 800-61 (preparation, detection, analysis, containment, eradication, recovery, post-incident), which is good for creating processes in Visio, but not as good for ticket status.  I've found that a lot of times containment, eradication, and recovery are rolled into one a single task, so again there's not a practical distinction.

## Categories
There are a couple industry standard incident categories that get talked about a lot, but I steer clear of them.  [NIST SP 800-61](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r2.pdf) has External/Removable media, Attrition, Web, Email, etc (which I find that an incident could easily fit in multiple of these categories) and [FIRST](https://www.first.org/resources/guides/csirt_case_classification.html) has Denial of Service, Forensics, Compromised Information, Unlawful Activity, Internal Hacking, External Hacking, Malware, etc (where only a few categories would be used for most incidents).

I like to categorize incidents (mostly) based on the component affected.  I find that it's less prone to mis-categorization.  These are some of the categories and example I find work best.
* **Access**
    * Sailpoint/Okta/AD requests
* **Account**
    * Account compromise
    * Account lockout
    * Brute Force Access Behavior Detected Over 1d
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
* **External Request (Other Org/ISP)**
  * Any request from an entity external to the company
* **Internal Request (HR/Legal)**
  * Request from HR or Legal to investigate something
* **Customer**
  * Fraud with customer’s account
* **Phishing**
  * Reported email
* **PII Leakage**
  * Exposed PII
  * Confidential Data Leakage
* **Policy**
  * VPN Connection from Non-Approved Location
  * Lightbox Break Glass Access
  * Emergency Break-Glass VPN Activity
* **Security Event - Misc**
  * Any security event that does not fit in these Types.
* **Stolen/Lost Device**
  * Stolen laptop
  * Lost laptop
* **Virus/Malware**
  * CrowdStrike alert
  * Cisco Firepower alert
  * FireEye Nx
  * Adware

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

Note: Be careful naming your categories.  For example, my team once had a category of "Investigation" for when Legal/HR wanted us to gather information for their investigation.  This category turned into a catch-all, since practically every alert requires "investigation".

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
- Make sure that this is used and has the info you need
- Explicitly state the minimum info needed and have it spelled out somewhere.  (eg - a wiki that says what "incident start time" is; whether when the bad thing first happened vs when it was declared an incident or a ticket was created)

## Metrics
- Having the fields filled out means you can have better quality metrics.  And automate gathering metrics.
- Make this another page all its own

## Problems/Opportunities:
- Making sure the fields get filled out and filled out correctly
- QA on tickets (managers/supervisors don't do it and ticket quality can suffer)
- Creating tickets for non-incident/non-alert stuff, like tuning detections, security questions from users, and non-security related things
- Alert queue vs ticket queue; eg - having several alerts for the same issue create multiple tickets
- Question: Are user reported emails an incident/alert?  (I say that they're non-incident, since just getting the email is a risk.  The incident is only if someone clicks the links, opens the attachment, etc.  Although is that any different than an alert where it turns out to be benign positive?) 





