---
layout: post
title: "AI Phishing and ASCII Smuggling: Fake Invoices That Neither the Filter Nor the Human Eye Can See"
date: 2026-09-22
categories: [news, training]
tags: [news, phishing, artificial-intelligence, ascii-smuggling, social-engineering, microsoft, training]
image:
  path: /assets/phishing-ia-ascii-smuggling.webp
  alt: "AI Phishing and ASCII Smuggling"
author: c4cker
---

Microsoft identified a campaign that sent over a million personalized emails to accounts payable
departments, using generative AI to fabricate invoices indistinguishable from real ones. In
parallel, they documented millions of emails that hide keywords with invisible Unicode characters,
breaking detection filters without the victim noticing anything odd on screen. Two different
techniques, same goal: that neither the filter nor the person on the other end detects the
deception.

---

## How the attack works

The campaign combines several layers of impersonation in a single email: the name of a real
executive in the sender, "reply to" and signature; invoices with branding, logos and a personalized
"Billed to" section with the organization's real name; and a fabricated conversation thread that
gives the invoice context to lower the target's guard. The payment instructions point to different
accounts depending on the target, making them harder to trace.

The goal is transfers of around 50,000 dollars per victim. Invoice fraud is nothing new — AI
removes the manual work of assembling each piece, allowing it to scale to a million emails without
losing personalization.

---

## The trick that hides the word from the filter

The second technique solves a different problem: how to hide words that would trigger an alert. The
method inserts invisible Unicode characters inside keywords such as "funding". To the human eye the
word reads normally; to a filter looking for exact matches, the byte sequence no longer matches
anything known.

Systems based on text matching or regular expressions don't catch it. Neither do machine learning
classifiers, unless they analyze a visual capture of the message instead of processing the raw
text. Microsoft reported millions of emails using this technique — it's already adopted at scale.

Neither of the two depends on malware or software vulnerabilities: they depend on someone reading,
trusting and acting. AI lowered the cost of producing the perfect deception; invisible Unicode
lowered the risk of it getting caught in a filter.

---

## What to do about it

- Verify bank account changes through a channel other than email — a call to the supplier's
  already-known number, not the one listed in the message.
- Be suspicious of "perfect" invoices with extra context built around them (threads, simulated
  approvals): it's a sign of an elaborate attack, not of greater legitimacy.
- Train accounts payable specifically on this pattern — "be suspicious of weird links" isn't enough
  when the attack is an invoice with flawless formatting.

No tool replaces a person trained to pause for a second before approving a payment.

---

## How we can help

This kind of campaign is designed to get past the filters and land directly with whoever has the
power to approve a payment. The last barrier, there, is the person — and that barrier can be
trained.

At KŌGA we run **Phishing Training**: we simulate realistic campaigns and train specifically on the
patterns that scams like this exploit, from executive impersonation to AI-fabricated invoices.

→ [Learn about our Training service at koga.ar](https://koga.ar/servicios#capacitaciones)

---

## Sources

- [KnowBe4 — AI-Assisted Phishing Campaign Sent Over a Million Personalized Emails](https://blog.knowbe4.com/ai-assisted-phishing-campaign-sent-over-a-million-personalized-emails)
- [KnowBe4 — Millions of Phishing Emails Use ASCII Smuggling to Bypass Security Filters](https://blog.knowbe4.com/millions-of-phishing-emails-use-ascii-smuggling-to-bypass-security-filters)
