Playbooks are written procedures for how perform a set of actions in a specific situation.  When we talk about playbooks here, we're talking about procedures for working a single alert and not a larger plan that involves multiple teams.

# Audience
When writing any piece of documentation, it's important to keep in mind your audience, and that's the case here as well.  The audience for most playbooks is going to be a security operations team member, but their experience level could be anywhere from brand-new-to-the-team to an experienced senior team member (who maybe hasn't worked the alert in a while).  The steps in the playbook need to be written such that the audience understands what's being said using language that they use day-to-day.  

# Assumptions
In order to keep playbooks from being too verbose, it's ideal to make assumptions about the audience.  Your assumptions should be written down and possibly added to a list of requirements for new team members.  For example, you might assume that the person knows the basics of using Splunk, so that you don't have add to the playbook how to login and perform a basic search.  A requirement here might be that they've completed the Splunk Essentials course.

# Make Things Easy
An analyst needs to focus on analyzing and not get lost in the maze of security infrastructure.  As much as possible, playbooks should make it easy to get to the information needed for that alert.  For example, if the procedure says to check something in CrowdStrike Falcon, then it should contain a link to it.  Or if the procedure says to gather some piece of information from Splunk, then it should have the text of the search so the analyst can copy/paste into Splunk, and not have to construct the search themselves.

# Goldilocks of Playbooks 
Balancing just the right amount details to put into a playbook can be tricky.  I've seen some playbooks that essentially say "Go investigate this" and other playbooks that are written like a 10-page treatise.  If there's not enough detail, then the playbook can't be performed.  If there's too much detail, then analysts are likely to get lost in the minutiae.  As Albert Einstein said, "Everything should be made as simple as possible, but not simpler".  Below are some suggestions of how to get the right amount of detail.

# Guidelines
**Analysts should follow the playbook, or the playbook should follow the analyst.**
* If the analyst and the playbook are not in sync, then one or both needs to change.

Playbooks should be **frictionless**, **explicit**, **concise**, and **easy to revise**. 
* **Frictionless** - Make it easy for the analyst to follow the procedure.  When mentioning a tool, web page, etc, provide a link that takes the analyst to it.  We don't want analysts taking time to find a link to a webpage or trying to figure out who to contact.
* **Explicit** - Use language that says precisely what the analyst should do. 
  * Start procedure lines with action verbs, for example "Click on ...", "Remove the ...", "Locate the ...".  Avoid phrases like "feel free to", "You might want to", etc. 
  * Be more prescriptive than descriptive.   For example, "Click on X.  Hover over Y.  Copy Z." rather than "On the right side of the screen under the three bars click on X.  Once you get to the next page, you should see Y around the middle of page.  You can hover over Y to see the value of Z.  You'll want to copy Z."
  * Replace pronouns with specific nouns.  For example, "Find the user and their manager and contact them." is more clear as "Find the user and their manager and then contact the manager."
* **Concise** - Write the playbook clearly, with minimal wordiness. 
  * Each line in the procedure should have an action item for the analyst to do.
  * Write one action per line, rather than multiple actions in a line.    
  * For example, change this:

1. A ticket is REQUIRED for any Break Glass connection to AWS Prod.
1. If a ticket is found and it is approved, close the alert.  Otherwise, post a message in #some-channel.

... to this:
1. Search Jira for the ticket related to Break Glass connection to AWS Prod.
1. Close the alert, if the ticket is approved.
1. Post a message in #some-channel, if there is no ticket or it is not approved.

  * **Easy to Revise** - Creating and updating playbooks should be democratized, so that even new analysts feel empowered to update them as needed.

Provide direction on what to do for each possible outcome
* Whether it's false positive, malicious, or somewhere in between.
* Escalations should say what is expected from the person/team that will work it next. 

Splunk queries should be verified by another analyst that they are well written.
What assumptions are you making?  For example:
* Does everyone know which tool/app/etc to that you’re talking about?  (Add a link to the tool)
* Does everyone know the search needed to get the enrichment?  (Spell it out, or give an example search)
* Does everyone know the acronyms that you are using?  (Create a wiki with common acronyms)
* Does everyone know who and how to contact the POC or escalation point?

# Example Playbook Format
This is an example format of a playbook.  There is no one right format for playbooks but each team's playbooks should have the same format for consistency.

### Detection_Title_Here

### TL;DR
This section is a concise summarization of the Investigate and Actions sections.  The audience for this section is the SOC analyst who is familiar with the event but maybe hasn't worked it in a while, and just needs a quick refresher, rather than having to read through the entire Incident Procedure section. This can be a short paragraph or simply a few bullet points.

### Objective
Say why we have this playbook and the potential impact if this goes undetected and/or how it could contribute to malicious activity.

### Event Description
This is a short description of what triggers the alert.

### Points of Contact
List the people and teams who may need to be contacted when this detection alerts.  This could include the IT or engineering team that is the owner of the system that triggered the alert, the SOC lead, CISO, etc.  Make sure to state the preferred method of contact for each team/person (whether Slack/Teams/email and the channel/email address).  Also, include at what time of day to contact them. (ie - if this alerts at 2AM on Saturday, do they need to be woken up or can it wait until Monday?)

### Investigation Procedures:
1. Do something.
1. Do something else.
NOTE: If you need to point something out or make a comment, make is a separate note so it doesn't look like part of the procedure step.
1. Do something else.
1. Take action.
1. Take another action.

### Useful Splunk/Snowflake/Elastic/etc Queries:
<query1, with description of what it does>

<query2, with description of what it does>


# Checklist when creating/reviewing the playbook procedure 
These are some things that the author of the playbook and the playbook reviewer can check before publishing the playbook.  This list is not comprehensive, so you'll want to add other checks to fit your environmnet.

* Do the Objective, Event Description, and Points of Contact sections make sense?
* Are points of contact (POCs) specifically named and channel named for where to contact them?
* Do the SIEM queries work and do they provide needed info for the alert?
* Do all tools and/or docs mentioned have links to them?
* Are all acronyms spelled out somewhere in the playbook?
* For the Investigation section:
  * Do the procedures say what information to gather and/or compare against?
  * Are there analysis criteria to help define the various situations?  (What are some of the various scenarios this could trigger on?)
  * Are various situations covered? false positive, true positive, partial compliance, medium impact, high impact, etc.
  * Does the time of day, or day of the week, affect how the action is executed?  Can it wait until the next shift or next day?
  * If there is no response from the first POC after a specific time, is there a second POC named?
  * Are there procedures for how to perform the needed action(s)?  Rotate credentials, delete Splunk logs, reimage a host, disable an account, block a domain, etc
  * Are there actions that need to be done regardless of the outcome?  Notify someone/team, update a lookup table, etc.
  * Are there escalation criteria to help define when to escalate?
  * Do the procedures say who (person or role) to escalate to?
  * Do the procedures say what the escalatee needs to do once the alert is escalated?
  * For non-SOC teams mentioned in the playbook, have you discussed with them what their response is/should be and what their expectations are 
 They might have different procedures than what you expect and/or different expectations (eg - how long to respond, what the required response is, etc)



