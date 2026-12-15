---
layout: post
title: "The Gentlemen: the ransomware that kills 180 processes before encrypting your network"
date: 2026-08-01
categories: [news]
tags: [news, ransomware, raas, malware, go, byovd, edr-killer]
image:
  path: /assets/gentleman-raas.png
  alt: "The Gentlemen Ransomware"
author: c4cker
---

Since July 2025, a group called **The Gentlemen** (also tracked as Storm-2697) has been racking up victims at a pace unprecedented among modern ransomware operations: 48 attacks in January 2026, 91 in February, more than 332 confirmed through June. It is a RaaS operation with ~20 members, its own affiliates and an in-house toolkit that wipes out defenses before encryption begins.

---

## How the attack works

The encryptor is written in Go, obfuscated with Garble, and requires a password to run — this complicates sandbox analysis and prevents accidental detonations. It targets Windows, Linux, NAS, ESXi (dedicated locker in C) and CSD environments.

A typical attack has three phases before the ransom note.

---

### Phase 1 — Initial access and reconnaissance (weeks before encryption)

The group gets in through known vulnerabilities in internet-exposed administrative interfaces: CVE-2024-55591 (FortiOS), CVE-2025-32433 (Erlang SSH) and CVE-2025-33073 (NTLM relay). Once inside, they spend two to six weeks doing reconnaissance, stealing data and preparing infrastructure before activating the ransomware. Encryption is the final step: by the time it's detected, exfiltration is already done.

---

### Phase 2 — GentleKiller: wiping out the defenses before starting

Before encrypting, they deploy **GentleKiller**: an in-house EDR-killing framework with more than 8 BYOVD (Bring Your Own Vulnerable Driver) variants. Unlike other groups, they don't leave evasion in each affiliate's hands — they distribute and maintain GentleKiller centrally, which gives consistency across attacks and lets them update it when a vendor patches the abused driver.

ESET documented that it targets more than 400 processes from ~48 security products (Microsoft Defender, CrowdStrike, Sophos, ESET), operating from kernel mode via legitimately signed but vulnerable drivers. User-mode protection is not enough to stop it.

In addition to security processes, the encryptor terminates around 180 processes and services: databases, backup software, enterprise applications — everything that keeps files in use.

---

### Phase 3 — Encryption and self-propagation

With the system cleared of defenses, the encryptor launches self-propagation in parallel across adjacent subnets — concurrent with encryption, not a later phase.

The cryptographic scheme uses an ephemeral Curve25519 key per file, encrypted with XChaCha20. Recovering one key does not decrypt the others.

Before encrypting, it erases forensic evidence: shadow copies (`vssadmin`/`wmic`), Windows logs (System, Application, Security), Prefetch, Defender logs and RDP/PowerShell history.

Lateral movement uses SystemBC (SOCKS5 with a custom RC4 protocol), Cobalt Strike, Mimikatz/comsvcs.dll for credential theft and PsExec/WMI/WinRM/scheduled tasks for propagation on Windows. For Linux and ESXi, PuTTY over SSH.

---

## The business model

The Gentlemen don't launch mass campaigns hoping a fraction will pay: they research and select targets manually, prioritizing significant ransoms. The prior exfiltration serves as a second lever — if you don't pay, they publish the data.

In June 2026 the group suffered a hackback: someone accessed their infrastructure and leaked operational data, analyzed by Check Point Research.

---

## Remediation and detection

### Patch the entry vectors

Three actively exploited CVEs as initial access, all with patches available:

| CVE | System |
|-----|---------|
| CVE-2024-55591 | FortiOS — management interface |
| CVE-2025-32433 | Erlang SSH |
| CVE-2025-33073 | NTLM relay |

### Immediate isolation IOC

`msimg32.dll` outside `C:\Windows\System32` is an indicator of active compromise — isolate the host immediately.

### Against GentleKiller and BYOVD

- Enable and keep up to date the **Microsoft Vulnerable Driver Blocklist** with HVCI enabled.
- Enable **Memory Integrity** — it blocks loading of unapproved drivers from kernel mode.
- Verify that the drivers abused by GentleKiller are on the blocklist: Safetica, Zemana, Qihoo 360, IObit and Huawei.
- EDR with **kernel-level tamper protection**, not just user-mode.
- **Memory capture in the EDR**: a dump during active encryption can recover the ephemeral keys before the malware wipes them.

### Reduce the lateral movement surface

- Restrict remote WMI, WinRM, PsExec and remote scheduled tasks where they aren't needed.
- Block unauthorized remote access tools (AnyDesk, PuTTY) on endpoints.
- Don't expose RDP, SSH or management consoles to the internet — VPN with MFA at a minimum.
- Audit and revoke `NullSessionShares`, `EveryoneIncludesAnonymous` and administrative `$` shares: they persist even after the malware is cleaned up if not explicitly remediated.
- Time-limited privileges with automatic de-escalation.

### Backups

The malware deletes shadow copies and logs before encrypting — network-connected backups are useless against this group.

- **Air-gapped or guaranteed-immutable** backups (S3 Object Lock, offline tape).
- Test restoration periodically.

### Detection — YARA and behavior

Check Point published a YARA rule for the locker. The characteristic strings are:

```
"Silent mode (don't rename files)"
"Encrypt only mapped and UNC network shares"
"README-GENTLEMEN.txt"
"gentlemen.bmp"
"gentlemen_system"
"[+] Encryption started"
```

Four or more of these strings in a PE = confirmed sample. Additional Sigma rules are available at SOC Prime.

For behavior-based detection:
- Process terminating 50+ processes in a short burst → critical alert.
- `vssadmin delete shadows` or `wevtutil cl System` → alert + automatic host isolation.
- Driver loaded from a path outside `C:\Windows\System32` → possible BYOVD abuse.

---

## Sources

- [Microsoft Security Blog — Dissecting a self-propagating Go encryptor](https://www.microsoft.com/en-us/security/blog/2026/05/28/the-gentlemen-ransomware-dissecting-a-self-propagating-go-encryptor/)
- [Unit42 / Palo Alto Networks — No Manners Here: The Ruthless Rise](https://unit42.paloaltonetworks.com/the-gentlemen-ransomware/)
- [ESET WeLiveSecurity — Killing me gently: Inside GentleKiller](https://www.welivesecurity.com/en/eset-research/killing-me-gently-inside-gentlemens-edr-killer-framework/)
- [Halcyon — Scaling Faster Than Any Other Group on Record](https://www.halcyon.ai/ransomware-research-reports/threat-assessment-the-gentlemen-ransomware-group)
- [Check Point Research — When the Ransomware Gang Gets Hacked](https://blog.checkpoint.com/research/when-the-ransomware-gang-gets-hacked-what-the-gentlemen-leak-reveals-about-modern-ransomware-risk/)
- [Group-IB — Hastalamuerte TTPs Analysis](https://www.group-ib.com/blog/hastalamuerte-gentlemen-raas-ttps/)
- [Huntress — Defense Evasion TTPs](https://www.huntress.com/blog/the-gentlemen-ransomware-defense-evasion-ttps)
- [BleepingComputer — Multiple EDR killers](https://www.bleepingcomputer.com/news/security/gentlemen-ransomware-uses-multiple-edr-killers-to-disable-defenses/)
- [The Hacker News — GentleKiller targeting 400 processes](https://thehackernews.com/2026/06/the-gentlemen-raas-uses-gentlekiller.html)
- [Decryption Digest — 332 Victims via FortiGate RaaS](https://www.decryptiondigest.com/blog/gentlemen-ransomware-active-campaign-2026)
