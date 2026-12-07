---
title: "Projects"
url: "/projects/"
summary: "Things I'm building - home labs, security tooling, and side projects."
ShowToc: true
TocOpen: false
ShowReadingTime: false
---

Stuff I'm building outside of writeups. This'll grow over time.

## Home Active Directory Lab

*Learning Adaptix, Creating AD Vulnerabilities, System Administration, and more...*

![AD lab](ad-lab-ascii.png)

This home lab I started from scratch, building it out to be created and destroyed. By me.

**The setup:**

- Two workstations to mimic employees
- One SIEM server running on Ubuntu
- One Kali Linux instance for my C2 framework
- And of course the DC

**What I'm doing in it:**

I want to learn the ins and outs of AD. I read the logs, I send attacks, I mimic employee behavior, I set up the DC to secure it against myself, and I build in vulnerabilities on purpose.

Some of what I'm planting and attacking:

- ESC1–17 certificate escalation paths (AD CS)
- Kerberoastable and AS-REP roastable accounts
- Certificate / PKI misconfigurations
- Passwords left sitting in memory
- Windows Defender evasion
- …and more to come

Continuous work in progress -> a never ending project.
