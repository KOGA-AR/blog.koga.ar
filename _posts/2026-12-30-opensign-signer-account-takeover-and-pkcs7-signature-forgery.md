---
layout: post
title: "Auditing OpenSign: Default Signer Credentials and Unauthenticated PKCS#7 Signature Forgery"
description: "Technical breakdown of two authorization vulnerabilities found in OpenSign: predictable signer credentials (CVE-2026-160414) and unauthenticated PKCS#7 signature forgery via signPdf (CVE-2026-162875)."
date: 2026-12-30 17:00:00 -0300
lang: en
categories: [research, web]
tags: [opensign, vulnerability-research, cve-2026-160414, cve-2026-162875, auth-bypass, pkcs7, parse-server, open-source]
image:
  path: /assets/opensign-vulns.png
  alt: "OpenSign security audit: default signer credentials and PKCS#7 signature forgery"
author: luken
---

On September 19, 2026, I audited the server-side authorization layer of [OpenSign](https://github.com/OpenSignLabs/OpenSign) (commit `e5f2c5c0a9f65ec01d8a53e4bf3a390c7ade7bcd`, tag `v2.41.3`), an open-source electronic signature platform built on Node.js, React, and Parse Server. That same day, I submitted three private vulnerability reports through GitHub Security Advisories with a standard 90-day coordinated disclosure window. Every verification step ran inside isolated local containers built from the public source tree, without sending a single packet to infrastructure operated by OpenSignLabs.

The 90-day disclosure window ended on December 18, 2026. More than a hundred days after submission, all three advisories remain in `triage` with no maintainer response. On December 26, VulnCheck published **CVE-2026-160414** for one of these issues after another researcher noted it publicly on Pull Request [#2375](https://github.com/OpenSignLabs/OpenSign/pull/2375). The second code vulnerability, which lets an unauthenticated caller substitute document bytes and obtain a valid PKCS#7 cryptographic signature from the tenant's signing certificate, remains unpatched on the repository's default branch and is now tracked as **CVE-2026-162875**, also published by VulnCheck.

---

## Summary of Reported Issues

| Private Advisory | Submitted (UTC) | Component | Affected Range | CWE | CVSS 3.1 | Status as of 2026-12-30 |
|---|---|---|---|---|---|---|
| `GHSA-p34g-8hmq-g883` | `2026-09-19T23:19:38Z` | `cloud/parsefunction/` (contact provisioning + login) | `v1.8.0` through `v3.3.3` | CWE-1391, CWE-1392, CWE-522 | **9.1** (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`) | In `triage`; published separately as `CVE-2026-160414`, unpatched |
| `GHSA-56q4-f6jw-3c62` | `2026-09-19T23:16:49Z` | `cloud/parsefunction/pdf/PDF.js` (`signPdf`) | `v2.3.2` through current HEAD | CWE-306, CWE-345, CWE-863 | **7.5** (`AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N`) | In `triage`; published separately as `CVE-2026-162875`, still present on default branch |
| `GHSA-2mxf-45jx-6vp4` | `2026-09-19T23:20:50Z` | `docs/.../opensign.yaml` and `origin/gh-pages` | Since commit `1e31203e13af` | CWE-615, CWE-522 | Unscored (secrets hygiene) | In `triage` |

![OpenSign authorization flaw data flows](/assets/opensign-attack-flow.svg)

---

## 1. Auto-Provisioned Signer Accounts Use Email as Password (`GHSA-p34g-8hmq-g883` / `CVE-2026-160414`)

Whenever an OpenSign user adds a contact or recipient, the backend provisions a real Parse `_User` record in the background and sets its password equal to the contact's email address. Four independent files inside `apps/OpenSignServer/cloud/parsefunction/` contain this pattern:

| File and Line | Introducing Commit | Date | First Affected Release |
|---|---|---|---|
| `linkContactToDoc.js:225` | `6c77bbfe751e` / `6f50de1ef1a3` | 2024-05-24 | `v1.8.0` (2024-06-10) |
| `savecontact.js:46` | `9952afcc3829` | 2024-10-29 | `v2.6.0` (2024-11-12) |
| `ContactBookAftersave.js:33` | `e29989117401` | 2025-02-10 | `v2.12.0` |
| `editContact.js:50` | `e29989117401` | 2025-02-10 | `v2.12.0` |

All four call sites execute the same user creation block:

```javascript
// apps/OpenSignServer/cloud/parsefunction/ContactBookAftersave.js:28-36
const _users = Parse.Object.extend('User');
const _user = new _users();
_user.set('name', Name);
_user.set('username', Email);
_user.set('email', Email);
_user.set('password', Email);
```

The Parse SDK rewrites `Parse.Object.extend('User')` to `_User` (`PERFORM_USER_REWRITE` defaults to `true`) and hashes the password through the standard user registration path. Because `ContactBookAftersave` runs as the `afterSave` hook on `contracts_Contactbook` (`cloud/main.js:70`), every contact created without a pre-existing `UserId` produces a login-capable account regardless of which UI screen or API endpoint triggered creation.

The codebase treats that `_User` row as an internal reference for attaching document ACLs (`_rperm` and `_wperm`), overlooking that any `_User` row with a password hash can authenticate. Nothing in `apps/OpenSignServer/index.js` blocks authentication on these rows: `verifyUserEmails` is set to `false` (`index.js:117`), no `beforeLogin` trigger exists, and `passwordPolicy` is omitted.

### Stock Parse Login Extends the Affected Range to `v1.8.0`

OpenSign registers an unauthenticated `loginuser` cloud function (`cloud/main.js:129`, introduced in `v2.19.0`) that wraps `Parse.User.logIn` and returns the user object alongside `sessionToken`. Restricting remediation or version analysis to `loginuser` misses the underlying platform behavior.

Parse Server exposes its built-in `POST /app/login` REST endpoint by default, and neither `index.js` nor the shipped `Caddyfile` restricts it. On a local container stack built from `Dockerhubfile` at `v2.41.3`, authenticating against `/app/login` with a provisioned contact's email address as both username and password immediately returns a live `sessionToken`. That session grants read access to `/app/users/me` and to any `contracts_Document` rows shared with the contact's ACL, whereas unauthenticated requests receive `101 Permission denied`. Running the identical check against a normally registered user (`alice@example.com`) fails with `Invalid username/password`, confirming the flaw lies in contact provisioning starting at **`v1.8.0`**.

### Two Amplifiers in the Source Tree

Source review uncovered two additional behaviors not documented in the public `CVE-2026-160414` summary.

First, contact creation echoes the plaintext password back in HTTP responses. `savecontact.js:61-63` runs `JSON.parse(JSON.stringify(res))` on the saved contact record and returns it unfiltered, exposing `UserId.password` in cleartext to any caller adding a contact (including unauthenticated callers reaching `linkcontacttodoc` at `cloud/main.js:100`).

Second, `usersignup.js:11-30` makes the predictable credential permanent if the contact later registers for a full OpenSign account. When `usersignup` finds an existing `_User` matching the email address, it skips account creation, performs a master-key `POST /loginAs` for that existing record, and returns a session without updating the password hash. Whatever password the user typed during signup is discarded, leaving `password == email` active on their full account.

> **Note on a latent defect in `usersignup.js:8`:** At `v2.41.3`, line 8 of `usersignup.js` calls `normalizeEmail(...)`, which is neither imported nor defined anywhere in the repository, throwing a `ReferenceError` before reaching the `loginAs` block. I highlighted this in the maintainer report because fixing only the missing `normalizeEmail` import without reworking lines 11 through 30 would immediately expose unauthenticated account takeover against any existing user via `/loginAs`.

---

## 2. Unauthenticated PKCS#7 Signature Forgery in `signPdf` (`GHSA-56q4-f6jw-3c62` / `CVE-2026-162875`)

The second vulnerability undermines the core security property of an electronic signature platform: document integrity and non-repudiation.

The `signPdf` cloud function (`apps/OpenSignServer/cloud/parsefunction/pdf/PDF.js`, registered at `cloud/main.js:86` with no validator) accepts a `docId` and a base64-encoded PDF buffer (`pdfFile`), signs that buffer using the server or tenant PKCS#7 certificate (`P12Signer`), stores the output as the document's `SignedUrl`, records a `Signed` entry in `AuditTrail`, and emails completion certificates to all parties.

### Regression Introduced in `v2.3.2`

Inspecting `git log` on `PDF.js` shows that through **`v2.3.1`**, `signPdf` enforced authentication unconditionally on entry:

```javascript
async function PDF(req) {
  try {
    if (!req?.user) {
      throw new Parse.Error(Parse.Error.INVALID_SESSION_TOKEN, 'User is not authenticated.');
    } else {
      // ...
```

On September 17, 2024, commit `cc1184834683` (*"feat: add disable OTP feature to directly sign document without verification"*, renamed the next day in `4caf9f598a6e` and shipped in **`v2.3.2`** on September 19, 2024) wrapped that check inside a conditional tied to a per-document boolean. That gate remains unchanged on the repository's default branch today:

```javascript
// apps/OpenSignServer/cloud/parsefunction/pdf/PDF.js:400-412
docQuery.equalTo('objectId', docId);
docQuery.notEqualTo('IsDeclined', true);
docQuery.notEqualTo('IsArchive', true);
const resDoc = await docQuery.first({ useMasterKey: true });
if (!resDoc) {
  throw new Parse.Error(Parse.Error.OBJECT_NOT_FOUND, 'Document not found.');
}
const IsEnableOTP = resDoc?.get('IsEnableOTP') || false;
// if `IsEnableOTP` is false then we don't have to check authentication
if (IsEnableOTP) {
  if (!req?.user) {
    throw new Parse.Error(Parse.Error.INVALID_SESSION_TOKEN, 'User is not authenticated.');
  }
}
```

Guest signers opening an emailed signing link have no Parse session when email OTP is disabled, which explains why the author removed the unconditional session check. However, no replacement link credential was added, and `IsEnableOTP` defaults to `false` across all eight document and template creation paths in the codebase (`Form.jsx`, `TemplatePlaceholder.jsx`, `EditTemplate.jsx`, `createDocumentFromApp.js`, `createBatchDocs.js`, `createDuplicate.js`, and `saveAsTemplate.js`). Skipping authentication is therefore the default execution path.

Although normal document creation populates per-object `_rperm` and `_wperm` ACLs in MongoDB (`DocumentAftersave.js:96-109`), `PDF.js` fetches the document with `{ useMasterKey: true }`, bypassing Parse ACLs and class-level permissions. Four design flaws inside `PDF.js` then combine:

- When `req.params.userId` is provided (`PDF.js:417-423`), the function only checks whether that ID appears in the document's `Signers` array, which `getDocument` discloses without authentication. When `userId` is omitted (`PDF.js:424-426`), execution falls into the `else` branch and sets `signUser = _resDoc.ExtUserPtr`, attributing the signature to the document owner who sent the agreement.
- At `PDF.js:453`, the function decodes `Buffer.from(req.params.pdfFile, 'base64')` directly from the client request without comparing hashes, page counts, or content against the original PDF stored at `_resDoc.URL`.
- Between `PDF.js:456` and `:509`, the server loads `process.env.PFX_BASE64` or the tenant's uploaded `TenantId.PfxFile` (fetched via master key) and signs the caller-supplied PDF bytes with `@signpdf/signpdf`.
- The lookup query (`PDF.js:399-401`) filters `IsDeclined` and `IsArchive`, leaving `IsCompleted` unchecked. Already executed agreements can be overwritten and re-signed with different PDF content.

### Cryptographic Verification and Scope

In a local test environment built from `Dockerhubfile` using `npm ci` against the committed lockfile (isolated internal MongoDB bridge and local MailHog sink), submitting a single unauthenticated request containing only `docId` and an altered `pdfFile` against a single-signer agreement caused the server to overwrite the stored contract, mark `IsCompleted: true`, and apply the tenant's PKCS#7 signature. Running `pdfsig` (`poppler-utils`) on the resulting file confirms cryptographic validity over the substituted PDF bytes:

```text
Signature #1:
  - Signature Field Name: Signature1
  - Signer Certificate Common Name: OpenSign
  - Signer full Distinguished Name: E=hello@opensignlabs.com,CN=OpenSign,O=OpenSign Labs,ST=New York,C=US
  - Signing Hash Algorithm: SHA-256
  - Signature Type: adbe.pkcs7.detached
  - Total document signed
  - Signature Validation: Signature is Valid.
```

For multi-signer agreements with `N` completion-relevant placeholders, the first unauthenticated call replaces `SignedUrl` and records a forged `AuditTrail` entry, while the `N`-th call triggers PKCS#7 signing and dispatches completion certificates:

```json
{
  "IsCompleted": true,
  "DocumentHash": "a8c6349e77d714d7f469e02133f94a027bb253f72a5ad3c9ba3d8d23cd97bb92",
  "AuditTrail": [
    {
      "UserPtr": "contracts_Users/WAvLrAboKc",
      "Activity": "Signed",
      "ipAddress": "192.168.107.1",
      "SignedOn": "2026-09-19T22:33:50.916Z"
    },
    {
      "UserPtr": "contracts_Contactbook/PuNmXaMUPS",
      "Activity": "Signed",
      "ipAddress": "192.168.107.1",
      "SignedOn": "2026-09-19T22:33:51.079Z"
    }
  ]
}
```

**Scope and preconditions:** Exploiting `signPdf` requires knowing a valid 10-character `docId`. Blind enumeration across tenants is blocked on standard creation flows because `contracts_Document` enforces authentication on `find` and restricts object ACLs. However, every invited signer and CC recipient receives the `docId` directly inside their emailed link (`${publicUrl}/recipientSignPdf/${doc.objectId}`). Any single recipient or CC on an agreement can therefore forge the signatures of all other signers and of the sender over arbitrary PDF content.

---

## 3. Non-Expiring Signed JWT Published in Documentation (`GHSA-2mxf-45jx-6vp4`)

The third report covers secrets exposure in published documentation artifacts. Inside `docs/docs/API-docs/v1.2/opensign.yaml` (introduced in commit `1e31203e13af0df75730943a9880`) and across three compiled Docusaurus JavaScript bundles served from `origin/gh-pages`, a real `app.opensignlabs.com/drafttemplate/<JWT>` URL was pasted into an OpenAPI `example:` field.

Offline decoding of the HS256-signed token reveals an `iat` timestamp, a production-formatted `template_id`, a real internal `@nxglabs.com` email address, and **no `exp` claim**. Because testing live OpenSignLabs hosts was out of scope, the token value was withheld from the report (and from this post) and its live validity was left untested. If the backend relies on token claims for expiration, deleting the YAML line is insufficient: closing the exposure requires rotating the `drafttemplate` signing secret and rebuilding `gh-pages`.

---

## Remediation for Self-Hosted Deployments

Because official upstream fixes for `CVE-2026-160414` and `CVE-2026-162875` (`signPdf`) have not shipped as of December 30, 2026, operators running self-hosted OpenSign instances exposed to untrusted networks should apply local patches and audit existing records.

### Hardening Contact Provisioning

Adding a `passwordPolicy` block to the Parse Server configuration in `apps/OpenSignServer/index.js` blocks `password == username` writes at the framework layer:

```diff
       verifyUserEmails: false,
+      passwordPolicy: {
+        doNotAllowUsername: true,
+        validatorPattern: /^.{12,}$/,
+      },
```

Operators should also replace `_user.set('password', Email)` with `crypto.randomBytes(32).toString('hex')` across all four provisioning files (`ContactBookAftersave.js:33`, `savecontact.js:46`, `linkContactToDoc.js:225`, and `editContact.js:50`), strip `UserId.password` and `UserId.sessionToken` before returning serialized contacts in `savecontact.js`, and run a database migration resetting password hashes on previously provisioned contact `_User` rows.

### Securing `signPdf` and Document Integrity

In `apps/OpenSignServer/cloud/parsefunction/pdf/PDF.js`:

1. Add `docQuery.notEqualTo('IsCompleted', true)` to prevent overwriting and re-signing finalized agreements.
2. Stop using `IsEnableOTP` as an authentication switch. Require either an authenticated `req.user` session authorized for the document or a signed, expiring, single-purpose capability token bound to `(docId, signerId, exp)` issued when the signing invitation email is sent.
3. Remove the fallback `else { signUser = _resDoc.ExtUserPtr }` when `userId` is omitted.
4. Do not trust client-supplied `req.params.pdfFile` bytes as the base contract: load the original PDF stored at `_resDoc.URL` server-side and apply only verified field values for the authenticated signer.

---

## Disclosure Timeline

| Date | Event |
|---|---|
| 2026-09-19 | Submitted three private advisories to `OpenSignLabs/OpenSign` via GitHub Private Vulnerability Reporting (`GHSA-56q4-f6jw-3c62`, `GHSA-p34g-8hmq-g883`, and `GHSA-2mxf-45jx-6vp4`) with a proposed 90-day disclosure window. |
| 2026-12-18 | 90-day disclosure period elapsed with no maintainer reply and all three advisories still in `triage`. |
| 2026-12-21 | Independent public mention of the `password == email` behavior in review comments on PR `#2375`. |
| 2026-12-26 | VulnCheck published `CVE-2026-160414` covering predictable contact account passwords. |
| 2026-12-30 | Public technical write-up published on the KŌGA blog following expiration of the coordinated disclosure window. |
| 2026-12-30 | VulnCheck published `CVE-2026-162875` covering missing authentication in `signPdf` (2026-12-31 01:40 UTC). |
| 2026-12-31 | OpenSign `v3.3.4` released with a fix for CVE-2026-160414. |
| 2027-01-01 | [PoC repository published](https://github.com/KOGA-AR/CVE-2026-160414) with a self-contained Docker lab and exploit script for CVE-2026-160414. |

---

## Source Code Audits and Application Security at KŌGA

Both code vulnerabilities stemmed from architectural shortcuts that automated scanners rarely flag: repurposing user authentication tables as ACL handles and treating a document configuration flag as proof of caller identity.

At **KŌGA**, we perform manual source code security audits and web application penetration testing focused on authorization logic, applied cryptography, and business-critical workflows. If your team builds proprietary software or self-hosts critical open-source platforms, [book a discovery call](https://cal.com/koga-security/discovery-call).

---

## References and Verification Artifacts

- Original GitHub Security Advisory submissions (private in `triage`): `GHSA-p34g-8hmq-g883`, `GHSA-56q4-f6jw-3c62`, and `GHSA-2mxf-45jx-6vp4`.
- NVD / CVE record: [CVE-2026-160414](https://nvd.nist.gov/vuln/detail/CVE-2026-160414) · [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-160414).
- CVE record: [CVE-2026-162875](https://www.cve.org/CVERecord?id=CVE-2026-162875).
- Proof of concept (CVE-2026-160414): [KOGA-AR/CVE-2026-160414](https://github.com/KOGA-AR/CVE-2026-160414) — Docker lab + exploit script.
- Audited commit: [OpenSignLabs/OpenSign @ e5f2c5c0a9f65ec01d8a53e4bf3a390c7ade7bcd (`v2.41.3`)](https://github.com/OpenSignLabs/OpenSign/tree/e5f2c5c0a9f65ec01d8a53e4bf3a390c7ade7bcd).
- SHA-256 digests of local verification artifacts (`signPdf`):
  - `545c6740d452c6b3f340e23ab4745c0b78347716cd8f98768f4b89684da460aa` (`signpdf-forged-signed.pdf`, single-signer document replaced and signed with the tenant certificate in one unauthenticated call).
  - `a8c6349e77d714d7f469e02133f94a027bb253f72a5ad3c9ba3d8d23cd97bb92` (`signpdf-two-signer-completed.pdf`, two-signer document completed without session credentials).
  - `704786555655b8afd845180b50b645d33f1303de9bb4ed8dd141ceea8dd20ac4` (`signpdf-resigned-after-complete.pdf`, completed agreement overwritten and re-signed).
