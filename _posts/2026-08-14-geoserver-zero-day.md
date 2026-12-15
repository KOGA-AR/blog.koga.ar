---
layout: post
title: "GeoServer Zero-Day: Active Exploitation With No Patch Available"
date: 2026-08-14
categories: [news]
tags: [news, zero-day, geoserver, rce, sql-injection, gis, critical-infrastructure]
image:
  path: /assets/geoserver-zero-day.png
  alt: "GeoServer zero-day — August 2026"
author: c4cker
---

On Tuesday, August 12, a researcher published on X the details of a SQL injection vulnerability in GeoServer — the open source map server used by governments, municipalities and critical infrastructure organizations worldwide. Hours later, exploitation attempts were already underway. As of this writing, no patch is available.

---

## What GeoServer is and why it matters

GeoServer is the standard server for publishing geospatial data: provincial land registries, territorial planning portals, public infrastructure maps, environmental monitoring systems. It's used by agencies that rarely show up in cybersecurity conversations but that sustain critical services.

In Argentina, several provincial and national agencies have it deployed. Tucumán runs an active GeoServer in its [IDET/GeoSPlan territorial information system](http://geosplan.tucuman.gov.ar/). The Ministry of Environment uses it for soil data from the NOA region. Salta has its cadastral geoportal tied to WFS/WMS services. They're not the only ones.

---

## The zero-day: SQL injection in `jsonArrayContains`

Researcher @q1uf3ng identified a flaw in GeoServer's `jsonArrayContains` function — a filter for querying JSON fields in databases. The problem is a classic one: the arguments it receives from the user aren't properly sanitized before being encoded into the database query.

Result: SQL injection. And under certain configurations — specifically when the data store is **PostGIS** or **Oracle JDBC** and the database runs with an administrator account — the SQL injection escalates to remote code execution on the server.

There's no CVE assigned. There's no patch. The researcher published the details openly on August 12.

## Active exploitation from day one

The firm watchTowr recorded exploitation attempts within hours of the disclosure. Jake Knott, principal researcher, described the activity as reconnaissance: attackers are scanning to identify exposed vulnerable instances, triggering errors to confirm whether the endpoint responds.

His warning: *"It's unlikely to stay that way for long. GeoServer has a history of being targeted and exploited at scale."*

The history is concrete. In 2024, CVE-2024-36401 (CVSS 9.8, also an RCE in GeoServer) was exploited by China-linked APT groups to compromise government bodies in Asia and a U.S. federal agency. CISA added it to its catalog of actively exploited vulnerabilities. The APT41 group used that flaw to deploy the SideWalk backdoor.

GeoServer is not a new target. It's a recurring target.

---

## The specific problem of the Argentine public sector

Most government GIS portals are exposed to the internet by design — their function is to be publicly accessible. That means the attack surface is, in many cases, directly on the internet with no additional layers of protection.

The concrete question: which Argentine GeoServer instances are running with PostGIS or Oracle JDBC, publicly exposed, with no access restrictions on the `jsonArrayContains` endpoint?

The honest answer is that most of the affected agencies don't know yet.

---

## What to do now

With no patch available, the options are containment measures:

**Identify exposed instances.** Audit which GeoServer servers are published to the internet. Search inventories, vendor infrastructure, the services the agency publishes for public access.

**Restrict access to the vulnerable endpoint.** If the service doesn't need to be open to the public internet, it shouldn't be. A WAF or network rules that block or restrict requests to the `jsonArrayContains` endpoint while waiting for the official patch.

**Monitor anomalous activity.** Unusual requests against GeoServer's filter endpoints, errors in the database layer, queries that don't match normal use of the system.

**Follow the official repository.** The GeoServer project will publish the patch. Apply it as soon as it's available — the window between disclosure and mass exploitation has already opened.

---

## Do you have GeoServer in your infrastructure?

At KŌGA we help agencies and companies identify exposure in services like GeoServer before someone else does: we map exposed instances, assess the data store configuration, and check whether traffic to those endpoints has the necessary controls.

If you have GeoServer in production — or if you don't know for sure whether your infrastructure has it — now is the time to check.

→ [Contact us at koga.ar](https://koga.ar/)

---

## Sources

- [SecurityWeek — Hackers Exploiting Unpatched GeoServer Zero-Day](https://www.securityweek.com/hackers-exploiting-unpatched-geoserver-zero-day/)
- [The Hacker News — Unpatched GeoServer Zero-Day Targeted in Active Exploitation Attempts](https://thehackernews.com/2026/08/unpatched-geoserver-zero-day-targeted.html)
- [The Hacker News — GeoServer Vulnerability Targeted to Deliver Backdoors (CVE-2024-36401)](https://thehackernews.com/2024/09/geoserver-vulnerability-targeted-by.html)
- [Fortinet — Threat Actors Exploit GeoServer CVE-2024-36401](https://www.fortinet.com/blog/threat-research/threat-actors-exploit-geoserver-vulnerability-cve-2024-36401)
