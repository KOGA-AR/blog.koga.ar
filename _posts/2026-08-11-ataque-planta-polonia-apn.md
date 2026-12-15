---
layout: post
title: "They Didn't Need an Exploit. They Used the Default Credentials."
date: 2026-08-11
categories: [news]
tags: [news, ics, ot-security, scada, sandworm, industrial-security, plc, siemens, apt]
image:
  path: /assets/poland-power-plant.png
  alt: "Attack on a power plant in Poland — December 2025"
author: c4cker
---

In December 2025, attackers linked to the Russian group Sandworm took remote control of a combined heat and power plant in Poland. They shut down a steam turbine. They wiped access to the industrial control systems. And they did it without exploiting any known vulnerability: no CVE, no zero-day, no sophisticated malware.

---

## The attack chain: eleven invisible days

Actual route: wind farm → private APN → heating plant.

The private **APN** (*Access Point Name*) network allowed client-to-client traffic between any devices. Private doesn't mean isolated.

**December 18:** attackers scanned the APN from a compromised wind farm (FortiGate with no MFA, admin access).

**December 25:** they connected to Siemens S7-300/1200/1500 PLCs over the native S7 protocol. Reconnaissance without malware — they needed no code, just the default administrator credentials of the WAGO PFC200 and unrestricted remote access.

**December 29, 5:30 AM:** they stopped the steam turbine, shut down water treatment, reset Moxa servers to factory defaults and assigned them unreachable IPs (127.0.0.1). 

**7:30 AM:** recovery began with the attacker still inside.

Eleven days between the scan and the destructive attack. Enough time to detect it. Nobody was monitoring the APN.

---

## First known instance: private APN as an OT vector

CERT Polska documented this as the first real-world attack using a private APN to reach industrial infrastructure.

ESET attributed it to **Sandworm** (Russian group, GRU) with medium confidence — TTPs overlap with the 2015/2016 Ukraine blackouts and NotPetya.

Key point: the techniques used don't require being a Russian APT. Pivoting through an APN, exploiting default credentials, speaking industrial protocols. None of it sophisticated. Effective because nobody maps them as vectors.

---

## Three questions for today

**Which systems have undocumented external connectivity?**

Private APNs, industrial modems, vendor remote monitoring devices — frequent blind spots. Installed by maintenance crews or third parties, not in the IT inventory. Unmapped = undefended.

How to check: ask the operations team which field devices have a remote connection. Ask vendors which devices they left installed for monitoring. If there's no clear answer, it's a blind spot.

**Remote access to controls without MFA?**

FortiGate in Poland: local credentials with no second factor. Whoever had those credentials got in as admin. The attacker needed no phishing, no vulnerabilities — the password was the one it shipped with.

Check: audit VPNs, remote management interfaces, SSH on industrial equipment. If they accept credentials without a second factor, they're entry doors.

**Is the OT network really isolated, or just separated on paper?**

APN with client-to-client traffic = no barrier. There's no firewall to break through to get from a wind farm to the control plant. Logical separation ≠ real isolation.

Verify: if a compromised machine on the monitoring network can reach the PLCs and controllers, the network isn't isolated — it's divided geographically, not technically.

---

## Detect before the damage is irreversible

In Poland they had eleven days: from December 18 to 29. Scanning, reconnaissance, preparation, then the strike at 5:30 AM. Enough time to detect it if someone had been monitoring anomalous traffic on the APN.

The organizations that contain this kind of attack have two things in common:

1. **Visibility into "private" networks** — they monitor APNs, vendor networks, maintenance VLANs, not just the corporate network.
2. **They know what should be connected** — if a port scan shows up on the APN, if someone tries to connect to a PLC from an unexpected address, that's a detectable anomaly.

What almost no organization has is that initial mapping: *"these are all our control systems, this is who should access them, this is what normal traffic should look like"*.

Without that map, the first attack is always the one that catches you by surprise.

---

## If your organization has connected physical infrastructure

At KŌGA we help companies understand their real exposure. It's not a theoretical audit: it's a practical map of what's exposed, who can reach it, and how to detect when something deviates from normal.

We do:

* **Asset discovery** on OT networks, APNs, vendor networks — everything that isn't in the official inventory.
* **Continuous 24/7 monitoring** to detect anomalous behavior before it causes damage.
* **Remote access audit** — VPNs, management interfaces, credentials, second factor.
* **Team training** — how to recognize unauthorized remote access attempts.

If your company has turbines, compressors, treatment systems, production lines, substations, or any critical machine connected to the network, and has never done an OT security assessment, now is the time.

→ [Contact us at koga.ar](https://koga.ar/) — map your exposure before someone else does.

---

## Sources

- [The Hacker News — Hackers Breach Polish Power Plant Controls via Private Cellular Network](https://thehackernews.com/2026/08/hackers-breach-polish-power-plant.html)
- [CERT Polska — Energy Sector Incident Report, December 2025](https://cert.pl/en/posts/2026/01/incident-report-energy-sector-2025/)
- [BleepingComputer — Hackers breached a small Polish energy plant via private APN](https://www.bleepingcomputer.com/news/security/hackers-breached-a-small-polish-energy-plant-via-private-apn-last-year/)
- [SecurityWeek — Novel Private APN Pivot Let Hackers Sabotage Second Polish Energy Facility](https://www.securityweek.com/novel-private-apn-pivot-let-hackers-sabotage-second-polish-energy-facility/)
- [Security Affairs — Hackers Cross From IT to OT Through a Private APN in Poland](https://securityaffairs.com/196955/security/hackers-cross-from-it-to-ot-through-a-private-apn-in-poland.html)
- [Industrial Cyber — CERT Polska details cyberattacks on Polish manufacturer, energy sites](https://industrialcyber.co/industrial-cyber-attacks/cert-polska-details-cyberattacks-on-polish-manufacturer-energy-sites-fails-to-disrupt-power-and-heat-supply/)
