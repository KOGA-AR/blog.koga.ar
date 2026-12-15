---
layout: post
title: "CVE-2026-63030 + CVE-2026-60137: from blind SQLi to RCE in WordPress, reproduced in a lab"
date: 2026-07-18
categories: [pentesting, web]
tags: [sqli, wordpress, sql-injection, wp2shell, docker, blind-sqli, rce, cve-2026-63030, cve-2026-60137]
image:
  path: /assets/wp2shell-image.png
  alt: "Wp2shell"
author: c4cker
---

This week WordPress released emergency patches (6.9.5 and 7.0.2, on July 17, 2026, with forced
auto-update) for a chain of two vulnerabilities: a route confusion in the REST "batch" endpoint
(**CVE-2026-63030**, reported by Adam Kues of Assetnote/Searchlight Cyber) that enables an
unauthenticated SQL injection in `WP_Query` (**CVE-2026-60137**, reported by TF1T, dtro and haongo).
Searchlight, which discovered the first bug, did not publish the technical details of the final jump
to RCE given its severity. At KOGA we built a local Docker lab to reproduce the chain with
[wp2shell-poc](https://github.com/Icex0/wp2shell-poc), a public PoC that covers the blind SQLi and,
with admin credentials already obtained, the jump to RCE via a webshell plugin.

An important clarification: what we reproduced — blind SQLi → hash → cracking → admin login → webshell —
**is not the unauthenticated 0-day** that some headlines hint at. It is the public PoC's path,
probably the same one Searchlight followed before keeping to themselves the final step that they did
achieve without authentication.

Full lab setup (Docker Compose + troubleshooting): [wp2shell](https://github.com/KOGA-AR/wp2shell).

---

## The vulnerability

Since 5.6, WordPress supports "batch requests" in its REST API: a POST to `/wp-json/batch/v1` (or
`/?rest_route=/batch/v1` without pretty permalinks) with a `requests` array that the core dispatches
internally as independent calls.

**CVE-2026-63030** (CVSS 3.1: **9.8 critical**, `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`, CNA WPScan) is
a route confusion in `serve_batch_request_v1()`: a malformed sub-request (of the `http://:` type)
desynchronizes the dispatcher's internal arrays (`$requests`/`$validation`/`$matches`), and a GET to
`/wp/v2/users` ends up executing in a validation context that doesn't belong to it. That "borrowed"
context is what lets the `author_exclude` parameter through unsanitized all the way to `WP_Query` —
and that is where **CVE-2026-60137** (CVSS 3.1: **5.9 medium**, `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N`,
CNA WPScan) hits, the actual SQLi, in the clause:

```
... post_author NOT IN (<value>) ...
```

A classic `NOT IN` injection, blind via timing (`SLEEP()`), with no session or nonce.

**Versions:** CVE-2026-63030 in 6.9.0–6.9.4 and 7.0.0–7.0.1; CVE-2026-60137 also in 6.8.0–6.8.5
(but there it is not reachable without auth, since the route confusion is missing). **Patches:** 6.9.5,
7.0.2 and a backport to 6.8.6, all on July 17, 2026, with forced auto-update.

The public PoC we used covers `check`/`read` (blind SQLi, no auth) and `shell` — but the latter
**requires admin credentials already obtained**; it is not the unauthenticated 0-day that some
mainstream outlets reported when talking about "RCE" without nuance.

A note on scoring: CISA, as ADP in NVD, published a second reading that flips the weight between
the two — 7.5 for 63030 and >9.1 for 60137 — by assuming the SQLi is directly reachable. We stick
with WPScan's numbers (the CNA that reported and scored both) because their vector better reflects
what we confirmed in the lab: 60137 alone, without the route confusion in between, has high attack
complexity (`AC:H`) and is not exploitable without auth on 6.8.x.

---

## The lab

Two instances pinned to an exact version with Docker Compose, each on its own isolated network and
bound only to `127.0.0.1`: `wordpress:6.9.4-php8.2-apache` (port 8096) and
`wordpress:7.0.1-php8.3-apache` (port 8097), each with its own MariaDB with no ports exposed to the
host.

Four problems of our own making that cost us more time than the SQLi:

- **`internal: true` on the network breaks port forwarding.** Without a gateway, Docker can't publish
  ports to the host — the bind to `127.0.0.1` stops working ("Connection refused"). Binding to
  loopback is already enough isolation; to block the container's outbound internet access, use
  `iptables`/`ufw` on the host, and don't touch the compose network.
- **Changing the network without recreating the stack breaks internal DNS.** When switching back to
  `internal: false`, WordPress threw `getaddrinfo for db failed`. Fix: `down` (without `-v`) + `up -d`
  so both containers reconnect to a fresh network.
- **"Plain" permalinks break `/wp-json/...`.** It's an Apache 404, not a WordPress one. The PoC
  already accounts for it with `--rest-route`, which uses the `?rest_route=` fallback.
- **The `$wp$2y$10$...` hash is not classic `phpass`.** Since WP 6.8 it's native bcrypt wrapped with a
  `$wp$` prefix. For hashcat mode `3200` you have to replace `$wp$` with a single `$` (don't delete it
  entirely, or the hash ends up 59 characters instead of 60 and you get "Token length exception").

---

## Reproducing the chain

```bash
python wp2shell.py check --rest-route http://127.0.0.1:8096
python wp2shell.py check --rest-route --confirm-sqli http://127.0.0.1:8096
python wp2shell.py read --rest-route --preset users http://127.0.0.1:8096
python wp2shell.py shell http://127.0.0.1:8096 --user admin --password '<password>' --cmd id
```

On 6.9.4, the batch probe confirms route confusion (`parse_path_failed`, `block_cannot_read`,
`rest_batch_not_allowed`), the timing confirmation shows a 0.04s baseline vs. 3.06s injected
(threshold 1.95s), and `read` extracts the user with their hash:

```
[+] 1|admin|$wp$2y$10$IIA5UGa1YDKJmjjQyRrsBu69/2jutTvONgL0In9NvZnoT1GrR0pFS
```

With the password known, `shell` authenticates, uploads the webshell plugin and runs commands:

```
uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

On 7.0.1 we ran the same sequence with an identical result — same markers, same timing pattern
(~3s over a ~0.05s baseline), a different user (`admin2`) with their hash, and final RCE as
`www-data`. The consistency across versions confirms it is the same bug, with no relevant changes
between those releases.

---

## Cracking the hash

```bash
echo '$wp$2y$10$IIA5UGa1YDKJmjjQyRrsBu69/2jutTvONgL0In9NvZnoT1GrR0pFS' \
  | sed 's/^\$wp\$/\$/' > hash_bcrypt.txt   # $2y$10$... (60 chars, valid bcrypt)

hashcat -m 3200 hash_bcrypt.txt /usr/share/SecLists/Passwords/Leaked-Databases/rockyou.txt
```

Bcrypt is slow by design, so cracking time depends on how high the real password ranks in the
wordlist — nothing like MD5/SHA1 on a GPU. In a real environment with strong passwords, this step is
the bottleneck: even with the SQLi confirmed, without a weak password the attacker doesn't reach the
final RCE.

---

## Mitigation

- **Update now** to 6.8.6 / 6.9.5 / 7.0.2 — WordPress already forced the auto-update, but it's worth
  confirming if you have that option disabled.
- Block `/wp-json/batch/v1` and `/?rest_route=/batch/v1` at the proxy level if you don't use batch
  requests (Wordfence already deployed a WAF rule for its customers on that same 07/17).
  Requests with malformed sub-requests (`http://:`, `///`) to that endpoint are the signature of the
  attack.
- Admin passwords with enough entropy remain the real last line of defense: the algorithm (bcrypt) is
  solid, the risk lies in the chosen password.

---

## Remediation (if you suspect you've already been exploited)

Updating closes the entry point, but it doesn't undo anything that happened before the patch. If your
site was in the affected range and publicly exposed between the introduction of the bug and
July 17, 2026, it's best to treat it as potentially compromised and not just as "already patched":

- **Review the access logs** for POSTs to `/wp-json/batch/v1` or `/?rest_route=/batch/v1`,
  especially with nested sub-requests or malformed paths (`http://:`, `///`). They are the signature
  of probing, whether or not it succeeded.
- **Audit `wp_users`** for administrator accounts you don't recognize, especially ones created after
  the date of the first suspicious access in the logs.
- **Review `wp-content/plugins/`** for plugin folders that weren't knowingly installed — the typical
  pattern of this chain is a randomly named directory like `wp2shell_<hex>` or similar,
  containing a single PHP file.
- **Rotate credentials and secrets**: passwords of all users with the admin role, and the `SALT`/
  `KEY` values in `wp-config.php` (`AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY`, `NONCE_KEY` and their
  `_SALT` pairs), which also invalidates all active sessions.
- **Look for recently modified files** outside of what's expected (`find wp-content -mtime -N
  -name "*.php"`), and compare the core against a clean install of the same version if there are
  doubts about integrity.
- **Review cron jobs** (`wp_options` → `cron`, and system crontabs if you have shell access) for
  scheduled tasks that don't belong.
- If there is concrete evidence of compromise (unknown plugin, unrecognized admin user,
  modified files), the safest option is to restore from a backup taken before the exposure window and
  only then apply the patch, rather than patching over a potentially compromised installation.

---

## Conclusion

Beyond the SQLi, what this exercise taught us the most were the infrastructure stumbles:
Docker networking, WordPress's change in hashing scheme, and the difference between "the endpoint
responds" and "the specific vulnerability exists". Full lab repo, with all of these problems
documented: [wp2shell](https://github.com/KOGA-AR/wp2shell).

If you administer or audit WordPress infrastructure and need to validate exposure to this chain or to
other vulnerabilities in your stack, this is the kind of work we do at KOGA in our
web pentesting engagements.

---

## Sources

- [GHSA-ff9f-jf42-662q — CVE-2026-63030](https://github.com/WordPress/wordpress-develop/security/advisories/GHSA-ff9f-jf42-662q)
- [GHSA-fpp7-x2x2-2mjf — CVE-2026-60137](https://github.com/WordPress/wordpress-develop/security/advisories/GHSA-fpp7-x2x2-2mjf)
- [WordPress 7.0.2 Security Release](https://wordpress.org/news/2026/07/wordpress-7-0-2-release/)
- Searchlight Cyber / Assetnote — discovery research post (no technical detail on the RCE)
- Technical analysis of the route confusion — Hadrian.io
- [wp2shell-poc](https://github.com/Icex0/wp2shell-poc) — public PoC used in this post
