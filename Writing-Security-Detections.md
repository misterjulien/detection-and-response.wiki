This section covers how to write a detection and what needs to go with it.

# What to Alert on
Before you can write a detection, you need to know what you need to detect on. Detection ideas can come from many places ... recent incidents, red team exercises, threat intel, etc. and should cover threat surfaces, malicous activity, and risky actions.

If you're starting from scratch, create detections on high-fidelity known-bad activity where if the activity happens it's always (or at least almost always) malicious. Examples of this include, powershell scripts in Windows registry run keys, running keyloggers, and malware signatures.

Once the known-bad activity is covered, create detections where the activity is most likey malicious except for certain users or hosts. An example of this is granting admin access to a user account, unless it was granted by a certain account from a certain host.

## Suggestions
Here are some suggestions for what to detect on.
* Out of the box offensive tools like Cobalt Strike and Metasploit.  Alert on the file hash or default user-agent.  (Advanced attackers will probably change the tool (ie - recompile) but they might not, and this is would be an easy win.)
* State changes like account creation/deactivation/re-activation/deleted or new startup added (Windows currentversion/run or Mac LaunchAgents)

# Beware of the Good Idea Fairy
Occasionally someone will come up with a "great idea" for a detection.  It could be something that produces alerts but are 100% of the time false positive, or no one has any idea how to respond to the alert but you'll "know it when you see it".  These detections often cause more headache than they're worth and cause frustration to your responders and hurt morale.
  
If you run into this, one way to defeat the Good Idea Fairy is to ask questions about why it's needed, how to detect it, is it actually detecting something bad or just something risky, how would someone respond to it, etc.  Hopefully answering these question will help them realize their mistake or refine the detection so that it's much better.  Occasionally someone higher up the chain will be the Good Idea Fairy.  If this is the case, you may need to just run with it until they come to their senses or just don't care about it anymore.

Don't be too hard on Good Idea Fairies.  We've all been one and probably will be one in the future. 

# Basic Elements of the Detection
These are some basic elements that each detection should have:
* Description of what the detection is actually looking for, including where the telemetry is coming from and when it might be a false positive.
* Unique name and identifier. (see below for details)  The name should be descriptive so that it's immediately understandable what it's detecting on.
* The author or/and who is the POC for questions about the detection.
* A link to the playbook.  (see below for details)

# Unique Identifiers
Each detection should have a unique identifier so that if/when a similar detection is created it's easier to distinguish between them.  It's best to add the ID to the beginning of the detection name.  The ID can be something as simple as just an incrementing number or something like the Mitre ATT&CK technique and an incrementing number (eg - T1078-001).  (If possible, give all the unique IDs the same number of characters, like "00001" so that sorting and searching is made easier.)

# Documentation
There are two pieces of documentation that are vital for each detection, a ticket and playbook.  The ticket is simply whatever you use to track work (eg - Jira, ServiceNow, etc).  In the ticket, you can document the things mentioned above in the Basic Elements of the Detection - description, telemetry source, owner,etc.

The playbook is one of those things that often gets overlooked and underdeveloped.  It simply says how to respond to the alert.  Without a playbook it's anyone's guess what exactly needs to get done for the alert.  Maybe one analyst will basicly ignore it (afterall, if it was important someone would have written a playbook) and another analyst will get their hair on fire and get everyone spun up about it.  Much can be said on this, so make sure to check out the Playbook page (when it gets written).

# Detection Best Practices
* As much as possible, have consistent fields in your alert output.  eg - time, description, severity, etc.
* Have a standard taxonomy for your field names.  Instead of having "src", "srcIP", "src_ip", "sourceIp", etc, come up with a single field name to use.
* Create a review process where a peer (or team of peers) reviews the detection.  This can include people from other teams that might take action on the alert.

