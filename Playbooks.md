Playbooks are written procedures for how perform a set of actions in a specific situation.  When we talk about playbooks here, we're talking about procedures for working a single alert and not a larger plan that involves multiple teams.

# Audience
When writing any piece of documentation, it's important to keep in mind your audience, and that's the case here as well.  The audience for most playbooks is going to be a security operations team member, but their experience level could be anywhere from brand-new-to-the-team to an experienced senior team member (who maybe hasn't worked the alert in a while).  The steps in the playbook need to be written such that the audience understands what's being said using language that they use day-to-day.  

# Assumptions
In order to keep playbooks from being too verbose, it's ideal to make assumptions about the audience.  Your assumptions should be written down and possibly added to a list of requirements for new team members.  For example, you might assume that the person knows the basics of using Splunk, so that you don't have add to the playbook how to login and perform a basic search.  A requirement here might be that they've completed the Splunk Essentials course.

# Make Things Easy
An analyst needs to focus on analyzing and not get lost in the maze of security infrastructure.  As much as possible, playbooks should make it easy to get to the information needed for that alert.  For example, if the procedure says to check something in CrowdStrike Falcon, then it should contain a link to it.  Or if the procedure says to gather some piece of information from Splunk, then it should have the text of the search so the analyst can copy/paste into Splunk, and not have to construct the search themselves.

# Goldilocks of Playbooks 
Balancing just the right amount details to put into a playbook can be tricky.  I've seen some playbooks that essentially say "Go investigate this" and other playbooks that are written like a 10-page treatise.  If there's not enough detail, then the playbook can't be performed.  If there's too much detail, then analysts are likely to get lost in the minutiae.  As Albert Einstein said, "Everything should be made as simple as possible, but not simpler".  Below are some suggestions of how to get the right amount of detail.

... 



