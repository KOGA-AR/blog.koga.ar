---
layout: post
title: "CRTO and CRTL: my experience with the Zero-Point Security certifications"
date: 2026-05-30
categories: [red-team, certifications]
tags: [crto, crtl, zero-point-security, cobalt-strike, red-team, active-directory]
image:
  path: /assets/banner_crtl_crto.png
  alt: "Cobalt Strike"
author: luken
---

Today I want to tell you about my experience with the two certifications offered by Zero-Point Security, the **Certified Red Team Operator** (CRTO) and the **Certified Red Team Leader** (CRTL).

 Although I've already been working professionally for a while, almost 3 years of experience as a Cybersecurity Analyst and Engineer, these certifications complement very well the knowledge I picked up in HackTheBox's Certified Penetration Tester Specialist (CPTS), which I passed exactly one year ago, on May 3rd, 2025.

At first, I bought the CRTL first, so I could study everything related to EDR evasion. That was my big mistake. 

---

## What are the CRTO and the CRTL?

The certifications offered by ZPS are aimed specifically at "Operators" in Red Teaming engagements, because we use a very well-known tool, Cobalt Strike. A very well-known closed-source Command-and-Control (C2) that, in my opinion, offers the best features for a red teamer. 

As I mentioned a bit above, my mistake was going straight to the CRTL, which, even though I understood it at first, I was missing all the Cobalt Strike fundamentals. Since I had never used a C2 before (everything very manual, proxychains, socat, multiple kitty windows, thanks s4vitar) it was a bit hard for me to understand the concepts that the CRTL already took for granted that you had to know. That's why I struggled a lot at the beginning, mostly because I was also just starting out in the world of malware development. That, plus work, plus KOGA starting to take off, it was getting way too hard for me.

So I made a decision: Buy the CRTO. And it was the best decision!

So, what are the certifications? 

The CRTO, or Certified Red Team Operator, is the first level of certification from Zero-Point Security. It is meant for those who want to learn to operate in a real Red Team engagement using Cobalt Strike as the main C2. The course covers the whole attack cycle: from initial access to domain dominance, going through lateral movement, privilege escalation, Kerberos, pivoting and basic OPSEC. It's not a "how to hack boxes" course, it's a course on how to operate in a real Active Directory environment in a coordinated and quiet way. It's the course that teaches you to think like an operator before teaching you the techniques.


The CRTL, or Certified Red Team Lead, is the second level and where things get really interesting. If the CRTO teaches you to use the tools, the CRTL teaches you to understand why they work, and more importantly, why you get detected. The focus is on modern EDR evasion: how to build a loader from scratch, what PIC code is and why it matters, how sleep masking works, call stack spoofing, load-time, runtime and post-exploitation evasion. The exam puts you in front of an environment with Elastic Defend active and measures you in each detection category separately. There's no room for cargo culting: either you understand what you're doing, or the EDR sees you.


---

## The course: Red Team Ops I and II

### Content and structure
Both courses are organized into modules that follow the attack cycle linearly, from initial access to domain dominance in the CRTO, and from C2 infrastructure to advanced EDR evasion in the CRTL. What I liked most is that they always get to the point. There's no theoretical filler for the sake of having it: each concept shows up at the moment you need it to move forward.
From the CRTO, the modules that left the biggest mark on me were the Active Directory ones: constrained delegation, unconstrained delegation and RBCD. For the first time I truly understood how the Kerberos chain of trust works and how it gets abused in a surgical way. Also the Malware Essentials, which were my first real contact with how malicious code is built and run in a controlled way.
From the CRTL, the whole evasion block is another level. Load-time, runtime and post-exploitation evasion are explained in a way that forces you to understand what's happening in memory, in the call stack, in the EDR, before you can apply any technique. And the vulnerable drivers module was a surprise: I didn't expect a red team course to go that deep into that territory, and it was one of the most enriching of the whole journey.

### Lab environment
It's the first time I emulate TTPs in an environment designed for that, and what surprised me most was how much it resembles real environments. It's not a CTF. There are no flags hidden in artificial places or forced paths. It's a Windows domain with multiple machines, real services, real configurations, and real problems. While doing the CRTL labs I was thinking about client environments I've seen with KOGA, and the similarity was uncomfortable in a good way.
Access is through Snap Labs. You can do the lab once a day, which forces you to plan each session and not waste it. The RTO I one has a domain environment with workstations, servers and a DC. The RTO II one raises the complexity considerably with more machines, more services and network restrictions that force you to think about pivoting and about how traffic moves inside the environment. It's not a lab that holds your hand: if something doesn't work, you have to understand why.

### Cobalt Strike as the central tool
Before these courses I had tried Havoc in some Vulnlab labs and touched Covenant out of curiosity, but neither convinced me nor did I really understand them. I had no real C2 foundation. That was part of the problem when I tried to start directly with the CRTL: the course assumes you know how to operate in CS, and I didn't even know what an SMB listener was for.
The CRTO builds that foundation from scratch. It teaches you to think in terms of beacons, listeners, SMB pivoting, aggressor scripts and BOFs before you have to worry about evasion. By the time you get to the CRTL you already have the right mental model and can focus on what matters: understanding why CS does what it does in memory, how it interacts with the EDR, and how to modify that behavior.
Malleable C2 profiles, the use of BOFs instead of fork-and-run to reduce telemetry, the difference between executing from the beacon versus spawning a child process, the course covers all of that with real depth. Not as a list of commands, but explaining the impact of each decision on what the EDR sees.
    
---


## The CRTO exam
The exam format is different from what you're probably used to. There are no flags. There's no list of objectives with points. There's only one goal: compromise a specific server within the environment and leave a file called rto.txt as proof. The exam grades you automatically when it detects it. The first attempt has a 48-hour time limit, the following ones 24, but you can pause the lab and resume it within a 7-day window. And attempts are unlimited.
That last point is important because it completely changes your relationship with the exam. There's no "if I fail, I lost everything" pressure. There's the pressure to understand.

### My experience
It took me three attempts. I'm not going to lie about that.
What held me back wasn't a specific technique I didn't know how to execute. It was orientation. Knowing which path to take in an environment you don't know, with multiple machines and possible vectors, is a different skill from knowing how Kerberos works. The course prepares you well, but the difference between reading about constrained delegation and having to decide in the exam whether that's the right path at that moment is considerable.
You enter the exam with access to an already compromised foothold machine where you implant your beacon. From there, it's time to move.
### Difficulty level

It's not directly comparable to HackTheBox's CPTS, even though I have both. They're different disciplines. The CPTS gives you an IP and you have to get to Domain Admin from scratch, enumeration included. The CRTO assumes you're already inside and has you operate. It's narrower in scope and deeper in what it evaluates within that scope. If you come from the world of traditional pentesting, the mental leap is real.

--- 

## The CRTL exam
The format is the same as the CRTO, with the same unlimited-attempts logic and the goal of writing rto2.txt on a specific server. The difference isn't in the format but in what the exam measures. The CRTL has an additional layer: the environment has an active EDR, and at the end of the exam it automatically evaluates how many detection categories you managed to avoid. You go through the operational objective and the evasion at the same time.

### My experience
It took me two attempts. What changed between the first and the second was how I configured and validated the evasion before operating, but I'm going to document that in detail in a separate cheatsheet so as not to give exam spoilers.
What I can say is that in the CRTL I spent more time configuring the evasion, testing the payload against the EDR and adjusting the configuration than executing the attack path itself. The operational objective, once you have a clean beacon, flows. The hard part is getting to that clean beacon. And that, in retrospect, is exactly what the course wants you to understand.

### Difficulty level
The material prepares you well for the attack path. For the evasion part, the material is also there, but the gap between understanding the concepts and applying them correctly under pressure is where the real exam lies. I finished the CRTL knowing exactly what had failed and why, which is probably the best sign that the exam is well designed.

---


Perfect. Here are the two blocks:

---

## What I liked the most

**The material.** The ZPS courses are written with a clarity that isn't common in this field. Each concept shows up when you need it, explained in a way that lets you understand the why before seeing the how. It's not a dump of commands with screenshots. It's material that you can tell was written by someone who deeply understands what they're teaching.

**The labs.** I already said it before, but it's worth repeating: I never felt like I was in a CTF. The environments look like what you see at real clients. That has a value that can't be artificially manufactured.

**The exam model.** Unlimited attempts with pausable time is a decision that completely changes the experience. It removes the artificial pressure and lets you focus on learning from your mistakes. I failed, understood why, and came back. That's exactly what a technical exam should be.

**The price.** Compared to what the market offers, ZPS is hard to justify not buying. Other certifications charge double or triple for less technical depth and without Cobalt Strike included. Here the lab price includes access to CS, which by itself costs hundreds of dollars a month. It's one of the few certs where the price/value ratio is genuinely hard to question.

**The community.** The ZPS Discord is one of the best resources of the course. There are people at every level, questions get answered quickly, and the level of the community is high. I never felt alone at a difficult point.

**The course doesn't hand you everything pre-chewed.** This might sound like a criticism, but it's the opposite. There are moments where the material gives you the concept and the environment, and you have to find the way yourself. That's what makes what you learn stick. The things that were hardest for me to get are the ones I remember best.

---

## Is it worth it?

100% recommended. For making the jump from Pentesting to Red Teaming, for me it's one of the best options.


---

## Resources I used

* https://racoten.github.io/Self-Taught-Course/Project/CrystalLoaders/CrystalLoaders_index.html 
* https://0xdbgman.github.io/posts/edr-internals-research-and-bypass/
* https://0xdbgman.github.io/posts/shellcode-loaders-the-art-of-execution/
* https://0xdbgman.github.io/posts/sec-controls-the-art-of-breaking-through/




