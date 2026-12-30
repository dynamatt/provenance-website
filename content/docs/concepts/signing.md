---
title: "Signing"
description: "Approve records with electronic signatures kept in the repository, checked offline, and require that every commit is signed."
---

`provenance sign` records who approved what, when, and what the signature
means. A signature is a small file in `.signatures/`, committed like any
other. Anyone with the repository can check it, with no server and no
network.

```text
 record's content ──▶ fingerprint ─┐
 who, role, meaning, commit ───────┼─▶ signed with the signer's key ─▶ dated by a
 the signatures before it ─────────┘                                   timestamp authority
                                                                            │
                                                   .signatures/<hash>.json ◀┘
```

| If someone… | Then |
| --- | --- |
| edits an approved record | it is unsigned again until someone signs the new content |
| reformats it, moves it, or renames its ID | the signature still counts: the content is the same |
| edits or forges a signature file | `validate` reports it as an error |
| deletes a signature that later ones follow | `validate` reports the gap |
| edits the schema, a rule or a template | `validate` reports it until someone with that role approves it |

A signature is on content, not on a commit, so it holds through a merge, a
squash or a rebase.

## Two keys

| | Approval key | Commit key |
| --- | --- | --- |
| Signs | Approvals, with `provenance sign` | Commits, with git |
| Made by | `provenance sign keygen` | `ssh-keygen` or `gpg`, as for any git host |
| Asks for its passphrase | Every time | As you set up git |
| Shows | A person decided to approve this | Whose key made this change |

A key belongs to one signer and one use, for ever. Keep both on your own
computer: `sign` refuses a key file inside a git repository. A forgotten
passphrase can't be recovered. Revoke that key and make another; what it
signed still counts.

## Signers

Signers are records of a type your project defines. `signer:` in its schema
says which fields hold the keys and roles, and who approves what:

```yaml
# schema/Person.yaml (extract)
type: Person
id_prefix: PER
signer:
  approval_keys: {field: approval_keys, key: key, revoked: revoked_from}
  commit_keys: {field: commit_keys, key: key, revoked: revoked_from}
  roles: roles
  meanings: SignatureMeaning
  approved_by: {role: quality, meaning: approved}
  configuration_approved_by: {role: configuration, meaning: approved}
  signs: […]   # what each role signs, below
```

| Key | Names |
| --- | --- |
| `approval_keys`, `commit_keys` | A list field, and its sub-fields for the key and the day it is revoked from |
| `roles` | The field listing the signer's roles, a list of an enum |
| `meanings` | The enum of what a signature can mean |
| `approved_by` | The role and meaning that approve a signer's record |
| `configuration_approved_by` | The role and meaning that approve `.component`, `schema/`, `rules/` and `templates/` |
| `signs` | Optional: [what each role signs](#what-each-role-signs) |

The names of the fields, roles and meanings are yours. The [starter]({{< relref "docs/concepts/starter-templates" >}})
includes a `Person` type set up this way.

A signer's keys and roles count only once their record is approved. Editing
the record changes nothing until it is approved again, so nobody can give
themselves a role.

### What each role signs

`signs:` says which records each role signs, and when, so nobody signs what
isn't theirs or what doesn't need it. Each row is a role, a meaning and a
[query]({{< relref "docs/concepts/rules" >}}). It goes under `signer:`:

```yaml
  signs:
    # Quality approves any record that has no such approval yet.
    - role: quality
      meaning: approved
      from: any
      where:
        field: signatures
        where:
          - {field: role, operator: equals, value: quality}
          - {field: meaning, operator: equals, value: approved}
          - {field: commit_in_history, operator: equals, value: true}
        aggregation: {type: count}
        operator: less_than
        value: 1
    # Engineering reviews requirements and designs, at any time.
    - role: engineering
      meaning: reviewed
      from: [Requirement, Design]
```

| `sign` is asked to | It |
| --- | --- |
| sign a record a row selects | signs it |
| sign one by name that no row selects | refuses, and says why |
| sign what changed, and no row selects some of it | leaves those out, and lists them |

An edit clears a record's signatures, so an approved record can be approved
again once it changes. Without `signs:`, any role signs any record.

This guides signers before they sign. What a record needs to be approved is
still [its own formula](#approved-means-signed), so a signature in the wrong
role approves nothing.

### See the roles

`provenance sign roles` lists what `--role` and `--meaning` can be in this
repository:

```text
quality
  held by: Alex Lee (PER-0001)
  approved: any entity, when the where: at schema/Person.yaml:19 holds

configuration
  held by: Alex Lee (PER-0001)
  approved: the configuration (sign --configuration)

engineering
  held by: nobody approved yet
  reviewed: Requirement, Design

automation
  held by: nobody approved yet
  signs nothing
```

## Set up a repository for signing

Done once, by the first signer. Here that is Alex Lee, `PER-0001`, who holds
the roles `quality` and `configuration`.

**1. Name a timestamp authority** in `.component`. It dates each signature,
so nobody can backdate one, and is sent only a hash. Several public ones are
free; ask yours for its root certificate.

```yaml
# .component (extract)
timestamp:
  url: https://timestamp.example.com
  roots: |
    -----BEGIN CERTIFICATE-----
    …
    -----END CERTIFICATE-----
```

**2. Make a key.** It asks for a new passphrase twice.

```bash
provenance sign keygen
```

```text
wrote /home/alex/.config/provenance/keys/191c2aa4e880b654.json
add this public key to the approval keys of your signer entity:
ed25519:9Z+I3MIL9uRfdSwql2kRFyeSOGOXCTGfXKY6CLz1GO0=
```

The file holds the locked private key and stays on Alex's computer. Only the
last line goes in the repository.

**3. Add the public key to your record**, and commit it with `.component`.

```yaml {hl_lines=["9-10"]}
# PER/922f774a096e.md
---
id: PER-0001
type: Person
name: Alex Lee
roles:
  - quality
  - configuration
approval_keys:
  - key: ed25519:9Z+I3MIL9uRfdSwql2kRFyeSOGOXCTGfXKY6CLz1GO0=
---
```

**4. Sign your own record.** This first signature, the *founding entry*,
starts the ledger. Nobody is approved yet, so it is the only time someone
not yet approved can sign.

```bash
provenance sign PER-0001 --meaning approved --role quality
```

```text
Alex Lee (PER-0001) signs 1 item of commit 0c5a081
as approved, in the role quality

PER-0001  Person  Alex Lee
  never signed before; whole:
  | ---
  | id: PER-0001
  | type: Person
  | name: Alex Lee
  | roles:
  |   - quality
  |   - configuration
  | approval_keys:
  |   - key: ed25519:9Z+I3MIL9uRfdSwql2kRFyeSOGOXCTGfXKY6CLz1GO0=
  | ---

Passphrase, to sign:
signed: .signatures/aaff6776746af8885edb2b5d915a709da20390aa5da1408321660fe6a85ff5be.json
commit it for the signature to count for everyone
```

**5. Approve the configuration**, then commit `.signatures/`.

```bash
provenance sign --configuration
```

```text
Alex Lee (PER-0001) signs 1 item of commit 0c5a081
as approved, in the role configuration

the configuration, never approved before; read each of its 30 files:
  .component
  rules/approval-signed.yaml
  …
  schema/Person.yaml

Passphrase, to sign:
signed: .signatures/86b2f715adcda08686097831f846bbba92b26cf5820879bcc176432befc31d60.json
commit it for the signature to count for everyone
```

**6. Keep a copy of the founding entry's hash outside the repository.**
`validate` prints it, and every exported page names it. Someone who replaced
the whole ledger with another would have a different one.

```text
signatures: founded by entry aaff6776746af8885edb2b5d915a709da20390aa5da1408321660fe6a85ff5be, Alex Lee (PER-0001)
0 errors, 0 warnings
```

## Add a signer

From here on, a new signer is approved by someone else: a person already in
the `approved_by` role, here `quality`. Sam Okafor joins as an engineer:

| Step | By | Do |
| --- | --- | --- |
| 1 | Sam | Runs `provenance sign keygen`, and keeps the key file |
| 2 | Sam | Adds a record with the public key it printed, below, and commits it |
| 3 | Alex | Checks with Sam that the key is theirs, then approves the record |
| 4 | Alex | Commits `.signatures/` |

```yaml
# PER/66b0c7472a25.md
---
id: PER-0002
type: Person
name: Sam Okafor
roles:
  - engineering
approval_keys:
  - key: ed25519:Uq2HGqPpCZiomEsSGRmsYuHXFbCxG0mXZCXszyt+QbI=
---
```

Until step 3, Sam can't sign:

```text
sign: PER-0002 is not an approved signer yet: someone in the role quality approves them with provenance sign PER-0002 --meaning approved --role quality
```

Alex runs that command, and sees Sam's roles and key before signing:

```text
Alex Lee (PER-0001) signs 1 item of commit d8ada68
as approved, in the role quality

PER-0002  Person  Sam Okafor
  never signed before; whole:
  | ---
  | id: PER-0002
  | type: Person
  | name: Sam Okafor
  | roles:
  |   - engineering
  | approval_keys:
  |   - key: ed25519:Uq2HGqPpCZiomEsSGRmsYuHXFbCxG0mXZCXszyt+QbI=
  | ---

Passphrase, to sign:
signed: .signatures/977ac4e907c1c7b95fe9d10f55f22b8571787b380369856207f6979df5961c86.json
commit it for the signature to count for everyone
```

A new role or key for an existing signer takes the same steps. Someone in
the approving role can approve a change to their own record, which a project
with one such person needs to replace a key. With two or more, a rule can
require somebody else, for the first signer too:

```yaml
# rules/signer-approved-by-another.yaml
severity: error
message: "nobody else has approved this signer's record"
from: Person
where:
  field: signatures
  where:
    - {field: role, operator: equals, value: quality}
    - {field: signer, operator: not_equals, value_of: ^id}
  aggregation: {type: count}
  operator: less_than
  value: 1
```

## Sign records

`sign` reads what is committed, so commit first.

| To sign | Run |
| --- | --- |
| Some records | `provenance sign REQ-0001 VER-0002 --meaning approved --role quality` |
| What changed on this branch | `provenance sign --changed-since main --meaning approved --role quality` |
| A removal | `provenance sign --removed REQ-0009 --meaning approved --role quality` |
| The configuration | `provenance sign --configuration` |

Before it asks for your passphrase, `sign` lists each record and what
changed in it since it was last signed. One signature can cover many
records, and each is then judged by itself: editing one leaves the rest
signed.

Approving a record can change a document that lists what is approved.
`--changed-since` leaves such a document out and names it: commit, then sign
it by itself.

To take an approval back, withdraw it. Its file stays, as the record that
it was made:

```bash
provenance sign --withdraw 3f1c0e5b7a VER-0002
```

## Approved means signed

Every record has a built-in list, `signatures`: one row for each signature
that counts for the content it has now.

| Field | Value |
| --- | --- |
| `signer` | A link to the signer's record |
| `date`, `time` | When, from the timestamp, in UTC |
| `meaning`, `role` | What it means, and the role it was made in |
| `commit` | The commit it was made on |
| `commit_in_history` | Whether that commit is still in the history |

So your schema decides what "approved" takes. Here it is one signature in
each of two roles, by two different people:

```yaml
- name: status
  type: calculated
  formula: >-
    IF(AND(COUNTUNIQUE(signatures[meaning = "approved", role = "verification"].signer) >= 1,
           COUNTUNIQUE(signatures[meaning = "approved", role = "quality"].signer) >= 1,
           COUNTUNIQUE(signatures[meaning = "approved"].signer) >= 2),
       "approved", "draft")
```

Nobody sets `status`, and an edit returns it to draft by itself.

A [rule]({{< relref "docs/concepts/rules" >}}) then says where approval is
required. `from: removed` selects records that were signed and are gone,
each with `identity`, `id`, `type` and `signatures`, those approving the
removal:

```yaml
# rules/removal-signed.yaml
severity: error
message: "a signed record was removed, and nobody has signed the removal as approved"
from: removed
where:
  field: signatures
  where: {field: meaning, operator: equals, value: approved}
  aggregation: {type: count}
  operator: less_than
  value: 1
```

## Check signatures

`provenance sign verify` lists every signature and what each covers:

```text
97e13db6121b  2026-12-26T01:18:41Z  J. Alvarez (PER-0001)  approved as quality
  REQ-0001: counts
  VER-0001: content changed
1 entries, 0 invalid
```

### Signature states

| State | Means | Do |
| --- | --- | --- |
| `counts` | The content is what was signed | Nothing |
| `counts, removed` | The removal was approved, and the record is gone | Nothing |
| `content changed` | It was edited since it was signed | Sign it again, if it needs approval |
| `removed` | The record is gone, and this signature isn't of its removal | Sign the removal, if your rules ask for it |
| `withdrawn` | A later signature took this one back | Sign it again, if it needs approval |
| `withdraws` | This is the later one, taking another back | Nothing |
| `doesn't count` | Its signer couldn't make it. The reason is given: a role they didn't hold, a key not approved or revoked, or a record whose own signatures change what it shows | Have someone who can sign it |
| `invalid` | The file was edited or forged, or follows one that is gone | Restore the file from git's history |

Only `counts` puts a row in the record's `signatures`.

### At the merge gate

`provenance validate` checks every signature too. These are
[built-in checks]({{< relref "docs/cli/validate#built-in-checks" >}}): every
repository has them, and they can't be turned off.

| Check | Severity | Reports |
| --- | --- | --- |
| `signature/entry` | error | A signature that is `invalid` |
| `signature/not-counted` | warning | One that `doesn't count`, and why |
| `signature/configuration-unapproved` | error | The configuration changed since it was approved, naming the files |
| `signature/unsettled` | error | A record's own signatures change what it shows, so none can hold |
| `schema/signs` | error | A row of `signs:` that can't be read |

A record that is only unsigned breaks none of these. Whether it has to be
signed is for [your rules](#approved-means-signed) to say.

The exported site prints each signature's name, date and time, meaning and
role on the pages it covers. To check a repository's signatures with no part
of Provenance, use the
[Python program in the cookbook]({{< relref "docs/cookbook/signatures-without-provenance" >}}).

## Signed commits

A rule can read the repository's commits with `from: commits`, so requiring
signed commits is your project's choice. The starter ships this rule:

```yaml
# rules/commit-signed.yaml
severity: error
message: "commit is not signed by an approved signer"
from: commits
where:
  field: signer
  operator: missing
```

It checks nothing until `.component` names where the signed history starts:

```yaml
signed_history_after:
  - 3f1c0e5b7a9d2c4e6f8091a2b3c4d5e6f7089abc   # the last commit before it
```

From then on every commit that one doesn't lead to is checked, whatever its
date and whichever side of a merge it came in on. A false history merged in
is reported commit by commit.

| Field of a commit | Value |
| --- | --- |
| `commit`, `date`, `author`, `subject` | As in [`changes`]({{< relref "docs/concepts/rules#what-changed-when" >}}) |
| `author_email`, `committer`, `committer_email` | As the commit writes them: claims, not proof |
| `message` | The whole message |
| `parents` | How many it has |
| `signer` | The signer whose commit key signed it; missing when there is none |

The same fields let a project report other things, such as an author who
isn't the signer, a squash made by the git host, or a message that doesn't
follow a pattern (`matches`, `not_matches`). The
[example repository](https://github.com/dynamatt/provenance-example/tree/main/rules)
has a rule for each.

In CI, fetch the whole history. Where the host checks out a temporary merge
of its own, point the rules at the branch's last commit:

```bash
provenance validate --commits-from "$BRANCH_HEAD"
```

A merge or edit made on a git host's website is signed with the host's own
key: give the host a signer record. Its signature shows the host made the
commit, not who asked for it.

A host may publish several keys in one block, as
[GitHub does](https://github.com/web-flow.gpg). Register each as a row of its
own: import the block into `gpg`, then `gpg --armor --export <fingerprint>`
writes one.

### AI agents

An agent needs a signer record only when it signs with a key that is nobody's
in the project:

| The agent runs | Commits are signed with | Signer record |
| --- | --- | --- |
| On someone's own computer | That person's commit key, as git is set up there | The person's, which exists already |
| In a cloud service that signs its commits | The service's key, the same for everyone who uses it | One for the service, as for a git host, with a role that approves nothing |
| In a cloud service that doesn't | None, so `commit-signed` reports them | None: sign the commits yourself before merging |

So people never share a key, and each person's agent needs no record of its
own. A person answers for what an agent commits with their key. A service's
key shows only that the service made the commit, for whichever of its users:
who may push to the repository is still for the git host to control.

Never give an agent an approval key or its passphrase. Approving is a person's
decision.

## Merging

| Merged by | Approvals | Signed commits | Starter's `signed-commit-in-history` |
| --- | --- | --- | --- |
| Merge commit | Count | Kept | Passes |
| Squash | Count | Lost, replaced by the host's | Reports each signature |
| Rebase | Count | Lost, rewritten | Reports each signature |

So a project that signs its commits merges with merge commits.

## When a key is stolen, or someone leaves

Set the key's revoked date on the signer's record, to the day it was stolen
if that is earlier than today, and have the record approved again.

- Approvals dated on or after that day stop counting, those already made
  included.
- Commits by that key pass only when an approval timestamped before that
  day shows they already existed.

When someone changes role, edit their roles and approve the record. What
they signed before still counts.

## What signatures don't show

- **Deleting the newest signature isn't reported.** The record goes back to
  draft, and git's history shows the deletion.
- **Deleting or replacing the whole ledger looks like a new project.** That
  is what the copy of the founding entry's hash is for.
- **A person who may approve can approve something wrong**, or give a role
  to the wrong person. Their signature stays as the evidence.

What your organisation has to do around the tool is on
[Compliance responsibilities]({{< relref "docs/concepts/compliance-responsibilities" >}}).
