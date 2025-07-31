---
layout: post
title: The Pyramid of Pain
date: 2025-06-30 12:00:00 +0100
categories :
  - techniques
tags:
  - C2s
  - Threat Intelligence
description: Understanding how real Threat actors operate
image: /assets/img/Learning/pyramid.png
---

# You need to know what the pyramid of pain mean


Threat actors can cause a lot of damage and they can be scary But what if I told you there's a framework that was designed to help blue teamers track and make the life of hackers harder.
It called Pyramid of pain and I actually just read about it in this tryhackmeroot https://tryhackme.com/room/pyramidofpainax

I recommend you watch this video also 

<iframe width="560" height="315" src="https://www.youtube.com/embed/SfyzKmViDIQ?si=Nu4ZQ2p2z_zeayfC" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Think of it as the ultimate "git gud" guide for defense teams, except instead of getting better at video games, you're getting better at making cybercriminals question their life choices.

## What Even Is This Thing?

The Pyramid of Pain isn't some ancient Egyptian security architecture (shocking, I know). It's a conceptual model that shows how much effort attackers need to invest when you detect and block different types of indicators. The higher you climb this pyramid, the more you make attackers want to throw their laptops out the window and become organic farmers instead.

Major security vendors like Cisco, CrowdStrike, and Microsoft have been preaching this gospel for years. Why? Because it actually works, and in cybersecurity, that's about as rare as finding a vulnerability that hackers *don't* try to exploit within 24 hours.

Ready to learn how to professionally ruin someone's day? Let's climb this pyramid.

## Level 1: Hash Values - The "Meh" Tier (Trivial)

Ah, hash values. The bottom of our pyramid, where attackers care about as much as you care about your ex's Instagram stories – which is to say, not at all.

### What Are Hash Values Anyway?

Hash values are like digital fingerprints, except they're actually useful. When you run a file through algorithms like MD5, SHA-1, or SHA-256, you get a unique string that identifies that exact file. It's basically how we tell files apart without having to manually inspect every single one like some kind of digital archaeologist.

**The Big Three Hash Algorithms:**
- **MD5**: Invented in 1992, about as secure as a screen door on a submarine. Seriously, it's been broken more times than New Year's resolutions.
- **SHA-1**: Created by the NSA in 1995. Even NIST said "nah, we're good" and deprecated it faster than you can say "hash collision."
- **SHA-256**: The current gold standard that's actually worth using, unlike your college degree in philosophy.

### Why Attackers Don't Care

Here's the brutal truth: detecting malware by its hash is like trying to catch a shape-shifter by taking their photo. One tiny modification – literally adding a single space to a file – and boom, completely different hash. 

**Example of How Stupidly Easy This Is:**

```powershell
# Original file hash
Get-FileHash malware.exe -Algorithm MD5
# Result: ABC123DEF456

# Add literally anything to the file
echo "lol" >> malware.exe

# New hash - completely different
Get-FileHash malware.exe -Algorithm MD5  
# Result: 789XYZ321QWE
```

So yeah, if your entire security strategy relies on hash-based detection, you're basically playing whack-a-mole with an infinite number of moles. Fun times.

**Pro tip:** Use hash values for quick malware identification and sharing IOCs, but don't bet your network security on them. That's like using a chocolate teapot – technically possible, but you're going to have a bad time.

## Level 2: IP Addresses - The "Script Kiddie Stumbler" (Easy)

Welcome to the green zone, where we start making script kiddies mildly inconvenienced. IP addresses are slightly more annoying for attackers to change than hashes, but let's not kid ourselves – we're still in "amateur hour" territory.

### Why IP Blocking Sometimes Works

Blocking malicious IP addresses is like putting a "Do Not Enter" sign on your front door. It'll stop the honest criminals, but anyone with half a brain cell will just... walk around it. Still, it's better than nothing, which is apparently where a lot of organizations set the bar.

Common IP-based defenses include:
- Firewall rules (the digital equivalent of a bouncer, except less effective)
- Geo-blocking (because apparently geography determines morality)
- Reputation-based filtering (judging IPs by their past mistakes – very mature)

### Enter Fast Flux: The Shape-Shifting Nightmare

Just when you thought IP blocking was semi-reliable, attackers discovered Fast Flux networks. It's basically musical chairs for IP addresses, except the music never stops and there are always more chairs.

Fast Flux works by constantly rotating IP addresses associated with a domain name. One minute evil.com points to 192.168.1.1, the next minute it's pointing to 10.0.0.1. It's like trying to hit a moving target while blindfolded and slightly drunk.

**Real Talk:** Fast Flux networks are why security professionals have trust issues. Just when you think you've blocked the bad guys, they pop up somewhere else like a cybercriminal game of whack-a-mole.

### The Cloud Makes Everything Worse

Thanks to cloud providers making it stupidly easy to spin up new instances, attackers can get fresh IP addresses faster than you can say "infrastructure as a service." Amazon, Google, and Microsoft have inadvertently become the world's largest enablers of IP address musical chairs.

Not that we're bitter or anything.

## Level 3: Domain Names - The "Slightly More Effort Required" Zone (Simple)

Congratulations! We've reached the teal zone, where attackers actually have to spend some money to annoy you. Domain names require registration, DNS configuration, and occasionally, a functioning brain cell. Revolutionary concepts, really.

### Why Domains Are *Slightly* Better

Unlike IP addresses that can be changed faster than a teenager's relationship status, domains require:
- Actually purchasing the domain (money = effort)
- Registering with a provider (paperwork = annoying)
- Configuring DNS records (technical knowledge = barrier)

Of course, domain providers have made this so easy that your grandmother could probably register a phishing domain while making her morning coffee, but hey, at least it's something.

### The Art of Looking Legitimate

Attackers have gotten disturbingly creative with domain names. They've moved past the obvious "payp4l.com" nonsense and into sophisticated territory that would make social engineers weep with pride.

**Punycode Attacks: Because Regular Deception Wasn't Enough**

Punycode lets attackers use Unicode characters that look identical to legitimate domains. So "microsoft.com" becomes "microsоft.com" (notice the Cyrillic 'o'). It's like evil twins, except for websites, and somehow even more sinister.

Your browser might catch this tomfoolery, but don't count on users to notice the difference. If users clicked on everything they were supposed to, we wouldn't need cybersecurity jobs in the first place.

### URL Shorteners: The Enablers

URL shortening services are basically the getaway cars of the internet. bit.ly, tinyurl.com, and their friends have made it trivially easy to hide malicious links behind innocent-looking URLs.

**Pro Tip:** Most URL shorteners let you preview the destination by adding a "+" to the end. Because apparently, making people manually type extra characters is our best defense against clickjacking. We've truly evolved as a species.

**Example Preview URLs:**
- bit.ly/suspicious-link+ 
- tinyurl.com/definitely-not-malware+
- goo.gl/trust-me-bro+

## Level 4: Host Artifacts - The "Now We're Cooking" Level (Annoying)

Welcome to yellow territory, where things get spicy and attackers start feeling actual pain. Host artifacts are the digital breadcrumbs that malware leaves behind, and they're significantly harder to change than the amateur-hour stuff we've covered so far.

### What Counts as Host Artifacts?

Host artifacts are basically everything malware does to make itself at home on your system:

**Registry Modifications**
- Because nothing says "I'm malware" like messing with Windows registry keys
- Persistence mechanisms that survive reboots (how thoughtful)
- Configuration changes that scream "I don't belong here"

**Suspicious Process Execution**
- Word.exe spawning PowerShell? Totally normal behavior (narrator: it was not normal)
- Random executables running from temp directories
- Processes with names like "definitely-not-malware.exe"

**File System Changes**  
- Dropped files in suspicious locations
- Modified system files
- New executables that weren't there yesterday

### Real-World Example: When Word Goes Rogue

Picture this: Your user opens what looks like a legitimate invoice, and suddenly Word is executing PowerShell commands. Because apparently, document editing now requires command-line access. This is like your calculator app suddenly needing access to your camera – technically possible, but deeply concerning.

The attack chain looks something like:
1. User opens malicious Word document
2. Macro executes (because macros are definitely still needed in 2024)
3. PowerShell downloads additional payloads
4. Malware establishes persistence
5. Your Monday is officially ruined

### Why This Level Actually Hurts

At this stage, attackers can't just change an IP address or register a new domain. They need to:
- Modify their malware's behavior patterns
- Change file locations and naming conventions
- Alter persistence mechanisms
- Basically rebuild parts of their toolkit

This is where script kiddies tap out and go back to DDoSing Minecraft servers. Only the semi-competent remain.

## Level 5: Network Artifacts - The "Git Gud or Git Out" Stage (Annoying)

Still in yellow territory, but now we're detecting the actual network-level shenanigans that malware performs. This is where attackers realize they can't just download some random toolkit and expect it to work.

### Network-Level Indicators

**User-Agent Strings: The Digital Fingerprint**
Every HTTP request includes a User-Agent string that basically announces what browser and OS you're using. Most legitimate browsers have standard User-Agent strings, but malware developers? They apparently failed creativity class.

Common malicious User-Agent patterns:
- Suspiciously old browser versions (Internet Explorer 6, anyone?)
- Completely fabricated strings that make no sense
- Strings that scream "I was written by someone who's never used a browser"

**Command and Control Communication Patterns**
Malware needs to phone home like a digital E.T., and these communication patterns are often detectable:
- Regular beacon intervals (because subtlety is overrated)
- Unusual HTTP methods or headers
- POST requests to suspicious endpoints
- Traffic patterns that stick out like a sore thumb

### The Power of Network Analysis

Tools like Wireshark and network security monitoring can catch these artifacts in real-time. When malware tries to communicate with its command and control server using a User-Agent string from 2003, it's about as subtle as a neon sign saying "PLEASE INVESTIGATE ME."

**Example Wireshark Command:**
```bash
tshark -Y http.request -T fields -e http.host -e http.user_agent -r suspicious_traffic.pcap
```

This command will extract all the User-Agent strings from HTTP traffic, making it trivially easy to spot the ones that look like they were generated by a random string generator having a bad day.

## Level 6: Tools - The "Actual Skill Required" Tier (Challenging)

Welcome to orange territory, where we separate the wheat from the chaff, the pros from the wannabes, and the people who actually know what they're doing from those who just download tools from GitHub.

### What Makes Tools Special?

Tools are the actual software that attackers use to accomplish their goals. Unlike the previous levels, tools represent significant investment in time, money, or skill:

**Custom Malware Development**
- Requires actual programming skills (shocking concept)
- Takes time to develop and test
- Needs ongoing maintenance and updates

**Commercial Tools**
- Cost money (attackers hate spending money)
- Often leave distinctive signatures
- May require licenses or subscriptions

**Specialized Utilities**
- Password crackers like Hashcat or John the Ripper  
- Network scanners like Nmap or Masscan
- Exploitation frameworks like Metasploit or Cobalt Strike

### Why This Level Hurts So Good

When you detect and block tools, attackers face several unpleasant options:

1. **Find Alternative Tools** - Requires research, testing, and potentially relearning workflows
2. **Modify Existing Tools** - Needs programming skills they might not have
3. **Develop Custom Tools** - Expensive, time-consuming, and requires actual talent
4. **Give Up and Find Easier Targets** - The option we're hoping for

### Detection Strategies That Actually Work

**YARA Rules: The Pattern Matching Heroes**
YARA rules are basically regular expressions for malware detection, except they actually work and don't make security engineers cry.

**Behavioral Analysis: Judging by Actions**
Instead of looking for specific files, analyze what programs actually do. If your calculator app starts making network connections to Eastern European IP addresses, that's probably worth investigating.

**Fuzzy Hashing: The "Close Enough" Detective**
Tools like SSDeep can identify similar files even when they've been slightly modified. It's like facial recognition for malware – creepy but effective.

### The Economic Reality

At this level, blocking attacks becomes economically painful for attackers. They've invested significant resources in their tools, and having them blocked means either accepting losses or making new investments. It's like having your car repossessed – technically recoverable, but expensive and annoying.

## Level 7: TTPs - The "Final Boss" Level (Tough)

Congratulations! You've reached the red zone at the top of our pyramid, where attackers either become legendary or give up and become legitimate penetration testers instead.

### TTPs: The Holy Grail of Detection

**Tactics, Techniques, and Procedures** represent the fundamental ways attackers operate. This isn't about specific tools or indicators – it's about understanding the underlying methodology behind attacks.

Think of it this way:
- **Tactics**: The "why" (gaining persistence, exfiltrating data)
- **Techniques**: The "what" (pass-the-hash, spear phishing)  
- **Procedures**: The "how" (specific implementation details)

### The MITRE ATT&CK Framework: Our Security Bible

MITRE ATT&CK is basically the Wikipedia of adversary tactics, except it's actually accurate and useful. It maps out every conceivable way attackers can compromise, persist in, and move through networks.

**Example TTP Chain:**
1. **Initial Access**: Spear phishing email with malicious attachment
2. **Execution**: User opens attachment, macro executes
3. **Persistence**: Registry key modification for startup execution  
4. **Privilege Escalation**: Token impersonation attack
5. **Lateral Movement**: Pass-the-hash to access other systems
6. **Exfiltration**: Data compression and staging for removal

### Why This Level is Absolutely Brutal for Attackers

When you detect and respond to TTPs effectively, you're not just blocking specific tools or indicators – you're countering entire attack methodologies. Attackers would need to:

- **Completely Change Their Approach** - Years of training and experience become worthless
- **Develop New Methodologies** - Requires deep understanding of systems and security  
- **Invest in Advanced Training** - Time and money they probably don't want to spend
- **Find Significantly Easier Targets** - The outcome we're optimizing for

### Real-World TTP Detection

**Pass-the-Hash Detection Example:**
When attackers use stolen password hashes to authenticate (because actually cracking passwords is so last decade), they create distinctive patterns in Windows Event Logs:

- Unusual logon types from service accounts
- Authentication events without corresponding password changes  
- Lateral movement patterns that don't match normal user behavior

Detecting this TTP means attackers can't use one of their most reliable post-compromise techniques. They'd need to develop entirely new methods for lateral movement, which is about as appealing as root canal surgery.

### The Nuclear Option: Threat Hunting

At the TTP level, you're not just responding to alerts – you're actively hunting for threats using behavioral analytics and threat intelligence. It's like being a digital detective, except your suspects are trying to steal everything that isn't nailed down.

Advanced threat hunting involves:
- Hypothesis-driven investigation
- Behavioral analysis and anomaly detection  
- Threat intelligence integration
- Custom detection rule development

When done properly, threat hunting can identify attacks that bypass all other detection methods. It's the ultimate "git gud" move in cybersecurity.

## Practical Application: Climbing Your Own Pyramid

Now for the fun part – actually applying this framework to make attackers miserable.

### Step 1: Assess Your Current Position

Be brutally honest about where your organization sits on this pyramid. Most places are stuck at levels 1-2, which is like bringing a plastic spoon to a sword fight – technically a weapon, but not particularly effective.

**Reality Check Questions:**
- Are you only blocking known-bad IP addresses? (Level 2 at best)
- Do you have behavioral detection capabilities? (Level 4-5)  
- Can you detect lateral movement techniques? (Level 6-7)
- Are you threat hunting proactively? (Level 7 mastery)

### Step 2: Build Upward Systematically

Don't try to jump straight to TTP detection if you can't properly handle hash-based alerts. That's like trying to run before you can walk, except the consequences involve data breaches instead of scraped knees.

**Recommended Progression:**
1. **Get the basics right** - Proper hash-based detection and IP blocking
2. **Add behavioral analysis** - Host and network artifact detection
3. **Implement tool detection** - YARA rules, behavioral signatures
4. **Master TTP identification** - Threat hunting and advanced analytics

### Step 3: Measure Your Impact

Track how your defensive improvements affect attacker behavior. The goal is to make attacks more expensive and time-consuming until adversaries decide your organization isn't worth the effort.

**Key Metrics:**
- **Dwell Time Reduction** - How quickly you detect compromises
- **Attack Progression Blocking** - Stopping attacks at earlier stages
- **Tool Effectiveness Degradation** - Making attacker tools less reliable
- **Campaign Disruption** - Forcing attackers to modify their entire approach

## The Economic Reality of Pyramid Climbing

Here's something most cybersecurity frameworks won't tell you: climbing the Pyramid of Pain isn't just about technology – it's about economics. Every level requires increasing investment in tools, training, and personnel.

**Level 1-2 Investment:** Basic tools, minimal training
**Level 3-4 Investment:** Moderate tooling, some specialized skills  
**Level 5-6 Investment:** Advanced platforms, experienced analysts
**Level 7 Investment:** Expert-level team, custom development, threat hunting capabilities

The good news? The return on investment increases exponentially as you climb higher. Blocking attacks at Level 7 prevents far more damage than catching them at Level 1-2.

## Common Mistakes That Will Ruin Your Day

**Mistake #1: Skipping Levels**
Trying to implement advanced threat hunting without proper foundational detection is like building a skyscraper on quicksand. It'll look impressive until everything collapses.

**Mistake #2: Tool Over-Reliance**  
Buying expensive security tools without proper processes and training is like giving a Formula 1 car to someone who just got their learner's permit. Expensive and likely to end badly.

**Mistake #3: Static Implementation**
The Pyramid of Pain isn't a "set it and forget it" framework. Attackers evolve, techniques change, and your defenses need to adapt accordingly.

**Mistake #4: Ignoring the Human Element**
All the technical controls in the world won't help if your users are clicking on everything that moves. Security awareness training isn't optional – it's survival.

## Integration with Modern Security Stacks

The Pyramid of Pain plays nicely with contemporary security architectures:

**SIEM Integration**
- Level 1-3 indicators feed into correlation rules
- Level 4-5 artifacts trigger behavioral analytics  
- Level 6-7 detection requires advanced hunting capabilities

**SOAR Platform Enhancement**  
- Automated response to low-level indicators
- Escalation workflows for high-level detections
- Playbook customization based on pyramid level

**Threat Intelligence Fusion**
- IOC feeds populate lower pyramid levels
- TTP intelligence enhances upper-level detection
- Attribution and campaign tracking across all levels

## Advanced Concepts: Beyond the Basic Pyramid

### The Pyramid of Pain 2.0: Cloud Edition

Traditional Pyramid of Pain assumes on-premise infrastructure, but cloud environments introduce new complexities:

**Cloud-Specific Artifacts:**
- Container image hashes and configurations
- Serverless function execution patterns  
- API call sequences and authentication flows
- Infrastructure-as-Code templates and modifications

**Cloud TTPs:**
- Credential stuffing against cloud consoles
- Lateral movement between cloud services
- Data exfiltration via cloud storage
- Privilege escalation through misconfigured IAM roles

### The DevSecOps Integration Challenge

Modern development practices require pyramid integration throughout the software development lifecycle:

**Shift-Left Security:**
- Hash-based scanning in CI/CD pipelines
- Static code analysis for artifact detection
- Runtime behavioral monitoring
- TTP-based security testing

## Future-Proofing Your Pyramid Strategy

### AI and Machine Learning Integration

Modern implementations leverage artificial intelligence to climb the pyramid more effectively:

**Enhanced Pattern Recognition:**
- ML-based behavioral analysis for host artifacts
- AI-driven network traffic analysis  
- Automated TTP correlation and attribution
- Predictive threat modeling based on historical patterns

**Automated Response Evolution:**
- Dynamic rule generation based on attack patterns
- Automated tool signature creation
- Self-tuning behavioral thresholds
- Intelligent alert prioritization

### Threat Intelligence Revolution

Next-generation pyramid implementations integrate real-time threat intelligence:

**Dynamic Indicator Feeds:**
- Continuous IOC updates across all pyramid levels
- Contextual threat actor attribution  
- Campaign-based TTP mapping
- Predictive attack path modeling

## The Psychology of Effective Defense

Understanding attacker psychology is crucial for pyramid implementation:

### Attacker Decision Trees

**Level 1-2 Reactions:** "This is annoying but easy to bypass"
**Level 3-4 Reactions:** "I need to modify my approach slightly"  
**Level 5-6 Reactions:** "This is getting expensive and time-consuming"
**Level 7 Reactions:** "Maybe I should find an easier target"

### The Deterrence Effect

Effective pyramid implementation creates deterrence through:
- **Increased Attack Costs:** More resources required per attack
- **Reduced Success Probability:** Higher chance of detection and failure
- **Reputational Risk:** Advanced defenses suggest sophisticated response capabilities

## Conclusion: Making Attackers Regret Their Life Choices

The Pyramid of Pain isn't just another cybersecurity framework – it's a systematic approach to making cybercriminals question their career choices. By climbing this pyramid methodically, you transform your organization from easy prey into a hardened target that attackers actively avoid.

Remember these key principles:

1. **Start with solid foundations** - Don't skip the basics
2. **Invest appropriately** - Higher levels require greater resources  
3. **Measure your impact** - Track how you're affecting attacker behavior
4. **Evolve continuously** - The threat landscape never stands still
5. **Focus on economics** - Make attacks too expensive to be worthwhile

The ultimate goal isn't perfect security (that's a myth anyway) – it's making your organization a sufficiently difficult target that attackers decide to bother someone else instead.

So go forth and build your pyramid. Make it tall, make it strong, and most importantly, make it painful for anyone trying to compromise your network. Your future self, your users, and your executive team will thank you.

And remember: in the eternal game of cat and mouse between attackers and defenders, it's always better to be the cat. Especially a well-armed, highly trained, thoroughly caffeinated cat with enterprise security tools and a bad attitude toward threat actors.

Now stop reading blog posts and go make some hackers cry.

---

*Final note: The satisfaction of watching attack campaigns fail against your defenses? Priceless. The look on your CISO's face when you prevent a major breach? Also priceless. Building a proper Pyramid of Pain implementation? Expensive but totally worth it.*
