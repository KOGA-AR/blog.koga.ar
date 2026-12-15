---
layout: post
title: "CVE-2026-85102 and CVE-2026-85103: Unauthenticated RCE in Check Point VPN"
date: 2026-09-10
categories: [news, pentesting]
tags: [news, vpn, check-point, rce, cve-2026-85102, cve-2026-85103, perimeter, external-pentesting]
image:
  path: /assets/checkpoint-vpn-rce.png
  alt: "Check Point VPN RCE"
author: c4cker
---

Check Point disclosed two critical vulnerabilities this week in the VPN certificate processing of
its Security Gateways, both with a CVSS of 9.8. Both allow unauthenticated remote code execution.
Emergency patches are already available — but the time between disclosure and active exploitation
for this kind of product is measured in days.

---

## The vulnerabilities

**CVE-2026-85102** is a flaw in certificate trust validation during VPN negotiation. The gateway
accepts a certificate presented by an attacker without properly verifying whether it is trusted,
which lets the negotiation go far enough to execute arbitrary code on the device. It affects both
Remote Access VPN and Site-to-Site configurations.

**CVE-2026-85103** is a heap-based buffer overflow in the ASN.1 decoder the gateway uses to
process the certificate structure. The overflow happens before any authenticity check, which turns
any incoming VPN connection into a potential vector. It affects Quantum Security Gateway and
Quantum Security Management.

Both require specific conditions to be exploited, but neither requires credentials or prior access
to the system. They were found by Check Point's own research team — with no evidence of active
exploitation or a public PoC at the time of writing.

---

## Why it matters in an external pentest

A Check Point gateway exposed to the internet with one of these two vulnerabilities is RCE from
the outside, with no credentials. In terms of external pentesting, it is the worst possible finding
on a perimeter device: full access to the appliance that controls the organization's network
traffic, with no need for phishing, no compromised credential, without going through any portal.

Check Point Quantum Security Gateway is one of the most widely deployed firewalls/VPNs in mid-size
and large corporate environments. If it shows up on the external attack surface without the patch
applied, it shows up in the report.

---

## What to do now

Check Point released emergency hotfixes for both CVEs. The affected products are:

- Quantum Security Gateway (all supported versions)
- Quantum Security Management
- Spark Firewall

**Patching is the only real mitigation.** Until the patch is applied:

- Verify whether the VPN service is exposed directly to the internet or only behind another access
  control.
- Monitor gateway logs for VPN negotiations with unknown certificates or from unexpected origins.
- If the appliance doesn't need Remote Access VPN enabled, disabling the service reduces the
  exposed surface.

---

## Do you know what your organization has exposed?

This kind of vulnerability shows up constantly in external assessments: perimeter devices running
unpatched versions, exposed to the internet without anyone knowing. The problem isn't just Check
Point — it's not having visibility into the real surface your organization presents to the
outside.

> **At KOGA we do external pentesting:** we map your attack surface, identify exposed devices and
> services, and validate what is exploitable before someone with real intentions does. If you use
> Check Point or any other VPN gateway and you're not certain about your exposure,
> [let's talk](https://koga.ar/services/#pentesting).

---

## Sources

- [The Hacker News — Check Point Discloses Two 9.8-Rated VPN Certificate Flaws](https://thehackernews.com/2026/09/check-point-discloses-two-98-rated-vpn.html)
- [CyberSecurityNews — Critical Check Point VPN Vulnerabilities Enable RCE](https://cybersecuritynews.com/check-point-vpn-vulnerabilities/)
- [Check Point Blog — Hotfix for Vulnerabilities in Deprecated IKEv1 VPN Protocol](https://blog.checkpoint.com/security/check-point-releases-important-hotfix-for-vulnerabilities-in-deprecated-ikev1-vpn-protocol/)
- [SOCRadar — CVE-2026-50751: Check Point VPN Auth Bypass](https://socprime.com/blog/cve-2026-50751-check-point-vpn-authentication-bypass-exploited-in-targeted-attacks/)
- [SecurityOnline — CVE-2026-85102 & 85103: Check Point VPN Flaws CVSS 9.8](https://securityonline.info/checkpoint-vpn-vulnerabilities/)
