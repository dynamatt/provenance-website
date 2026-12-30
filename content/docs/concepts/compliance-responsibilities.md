---
title: "Compliance responsibilities"
description: "What a regulation asks of your organisation when you sign with Provenance, with templates to start from."
---

Provenance records signatures and checks them. A regulation also asks
things of the organisation that no tool can do for it. This page lists
them, with templates to adapt. It is orientation, not legal advice: your
quality system decides what is enough.

## What stays with you

| Responsibility | Why | Regulation |
| --- | --- | --- |
| Check a person's identity before approving their signer record | The tool proves which key signed, not who holds it | 21 CFR 11.100(b) |
| Certify to FDA that your electronic signatures are binding | Due before, or when, you first use them | 21 CFR 11.100(c) |
| Have a signature policy, and have each signer accept it | People are accountable for what is signed in their name | 21 CFR 11.10(j) |
| Keep passphrases secret, one person to a key | A shared key is nobody's signature | 21 CFR 11.200, 11.300 |
| Say what to do when a key is lost or stolen, and do it quickly | Provenance honours a revocation once someone records it | 21 CFR 11.300(c) |
| Train the people who sign and approve | | 21 CFR 11.10(i) |
| Control who can reach the git host, and with what rights | An administrator can turn the merge gate off | 21 CFR 11.10(d), (g) |
| Protect the workflow that runs `validate` | Whoever edits it can skip the checks | 21 CFR 11.10(a), (k) |
| Allow only merge commits, if you sign commits | A squash or rebase drops the branch's signed commits | Your procedure |
| Keep the founding entry's hash outside the repository | It exposes a replaced ledger | 21 CFR 11.10(e) |
| Back up the repository, and keep it as long as the records | | 21 CFR 11.10(c), ISO 13485:2016 §4.2.5 |
| Validate Provenance for your use | | 21 CFR 11.10(a), ISO 13485:2016 §4.1.6 |

Signing by company login, planned for a later release, will add one more:
monitoring the login provider.

## Git host settings

| Setting | Set to | Why |
| --- | --- | --- |
| Protected main branch | On, administrators included | Every change passes the gate |
| Required check | The job that runs `validate` | A failing check blocks the merge |
| Merge methods | Merge commits only | Keeps signed commits and the commits approvals were made on |
| Force pushes and branch deletion | Blocked on main | History stays |
| Changes to the CI configuration, such as `.github/workflows/` on GitHub | Reviewed by a named owner | The gate itself is protected |

## Templates

### Signature policy

> **Electronic signature policy**
>
> 1. My approval key is mine alone. I will not share it or its passphrase,
>    or sign for anyone else.
> 2. A signature made with my key is the legally binding equivalent of my
>    handwritten signature.
> 3. I read what `provenance sign` lists before I enter my passphrase.
> 4. If my key or passphrase may be lost, copied or known to anyone, I tell
>    *[role]* the same day, with the last day I am sure it was safe.
> 5. The meanings I may sign with are *[approved, …]*, and my roles are those
>    on my signer record.
>
> Name, date, signature: *[…]*

### Adding a signer

| Step | By | Record |
| --- | --- | --- |
| Identity checked: *[how, such as government ID or HR record]* | *[role]* | *[date]* |
| Signature policy accepted | The signer | *[date, where kept]* |
| Training completed | The signer | *[date, where kept]* |
| Public key received from the signer in person or by *[a channel you trust]* | *[role]* | *[key]* |
| Signer record approved with `provenance sign` | *[role]* | *[entry hash]* |

### Certification to FDA

Send one for the organisation, not one for each person. FDA says
[where and how](https://www.fda.gov/industry/getting-started-esg-nextgen/letters-non-repudiation-agreement),
with sample letters; the requirement is
[21 CFR 11.100(c)](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11/subpart-C/section-11.100).

> *[Letterhead, date]*
>
> Under 21 CFR 11.100(c), *[organisation]* certifies that the electronic
> signatures in its systems, used on or after *[date]*, are intended to be
> the legally binding equivalent of traditional handwritten signatures.
>
> *[Handwritten signature, name, title]*

### Founding entry

Keep this where changing the repository can't change it, such as your
document control system.

| | |
| --- | --- |
| Repository | *[URL]* |
| Founding entry | *[the 64 digits `provenance validate` prints]* |
| Founding signer | *[name, signer record's ID]* |
| Recorded by, on | *[name, date]* |

Compare it at each audit and release.

### Lost or stolen key

| Step | By | When |
| --- | --- | --- |
| Set the revoked date on the signer's record: the first day the key may have been misused | *[role]* | Same day |
| Approve the record | *[role that approves signers]* | Same day |
| Review what `provenance sign verify` now reports as not counted, and sign again what still stands | *[role]* | *[n]* days |
| Make a new key, and approve it on the record | The signer, *[role]* | Before they next sign |
| Record what happened | *[role]* | *[n]* days |
