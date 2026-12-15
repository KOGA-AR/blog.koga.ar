---
layout: post
title: "Medusa Has Now Claimed Over 500 Victims and Keeps Adding More"
date: 2026-08-19
categories: [news]
tags: [news, ransomware, medusa, raas, critical-infrastructure, cisa]
image:
  path: /assets/medusa-ransomware.png
  alt: "Medusa Ransomware — August 2026 update"
author: c4cker
---

CISA, the FBI and the U.S. Department of Health updated their joint advisory on Medusa yesterday: the ransomware group has now surpassed 500 compromised critical infrastructure organizations since 2021. The count was 300 barely a year and a half ago. The pace isn't slowing down.

---

## Ransomware: What Is It?

Context: ransomware is malware that encrypts your files and demands a ransom to give them back. It's not advisable to get involved in paying it, because before encrypting they steal your data, and — whether you pay or not — they may not decrypt anything and may even sell that data anyway.

Medusa works as Ransomware-as-a-Service: a core group of developers builds the malware and rents it out to affiliates, who keep most of the ransom. A franchise model, applied to cybercrime.

---

## How they get in

Two known, well-documented routes:

**Unpatched vulnerabilities.** Medusa affiliates actively exploit CVE-2024-1709 (ConnectWise ScreenConnect) and CVE-2023-48788 (Fortinet FortiClient EMS) — both with a patch available for over a year. If your organization still hasn't fixed them, you're an easy target.

**Initial access brokers.** Medusa recruits "brokers" on cybercrime forums who already have stolen credentials or purchased access. They pay anywhere from 100 dollars to 1 million, depending on the quality of the access. Phishing remains the cheapest entry point for obtaining those credentials.

Once inside, they use legitimate tools to go unnoticed: Advanced IP Scanner and SoftPerfect to map the network, AnyDesk and PsExec to move laterally, Mimikatz to steal credentials, rclone to exfiltrate the data before encrypting everything. None of that triggers a traditional antivirus alarm — they're tools any system administrator also uses.

---

## Who's in the crosshairs

Public health, the defense industrial base, critical manufacturing, government, technology and financial services. These sectors aren't chosen at random: they're the ones that can least afford a downed system and, often, the slowest to update their infrastructure.

---

## What to do about it

Neither of the two entry routes requires magic to close:

- Patch ScreenConnect and FortiClient EMS if you have them in production; and in general keep up to date any system with exposed remote access.
- Segment the network. If an affiliate gets in through one machine, they shouldn't be able to move freely to the rest.
- Restrict remote access from untrusted origins — uncontrolled RDP and VPN are the free pass for groups like this.
- Watch for legitimate tools being used outside their usual pattern. A PsExec or an rclone running where it shouldn't is the earliest signal you'll get.

That last point is, in practice, the hardest to sustain without help: it requires eyes on the network 24 hours a day, not a weekly review.

---

## How we can help

If it hasn't happened to you yet, you're on the right track, but as they say, "Better safe than sorry". You can also take our **KŌGA Training** to avoid bad practices and the entry points through phishing, and greatly reduce the surface and opportunity for attacks like this.

At KŌGA we identify whether your organization has exposed the same doors Medusa has already exploited in hundreds of victims — with our **Pentesting** service we assess unpatched known vulnerabilities and misconfigured remote access. And with **ZEN**, our 24/7 monitoring service, we detect that anomalous use of legitimate tools — the exact moment when an attack can still be stopped before it reaches encryption.


→ [Learn about our services at koga.ar](https://koga.ar/servicios)

---

## Sources

- [CISA — #StopRansomware: Medusa Ransomware (August 2026 update)](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-071a)
- [BleepingComputer — CISA: Medusa ransomware hit over 500 critical infrastructure orgs](https://www.bleepingcomputer.com/news/security/cisa-medusa-ransomware-hit-over-500-critical-infrastructure-orgs/)
- [Industrial Cyber — US exposes Medusa ransomware threat](https://industrialcyber.co/cisa/us-exposes-medusa-ransomware-threat-as-over-300-organizations-targeted-across-critical-infrastructure-sector/)
