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
```

| Key | Names |
| --- | --- |
| `approval_keys`, `commit_keys` | A list field, and its sub-fields for the key and the day it is revoked from |
| `roles` | The field listing the signer's roles, a list of an enum |
| `meanings` | The enum of what a signature can mean |
| `approved_by` | The role and meaning that approve a signer's record |
| `configuration_approved_by` | The role and meaning that approve `.component`, `schema/`, `rules/` and `templates/` |

The names of the fields, roles and meanings are yours. A signer can be a
person, an automated agent or a git host: give the last two a role that
approves nothing. The [starter]({{< relref "docs/concepts/starter-templates" >}})
includes a `Person` type set up this way.

A signer's keys and roles count only once their record is approved. Editing
the record changes nothing until it is approved again, so nobody can give
themselves a role.

## Set up

1. **Name a timestamp authority** in `.component`. It dates each signature,
   so nobody can backdate one, and is sent only a hash. Several public ones
   are free; ask yours for its root certificate.

   ```yaml
   timestamp:
     url: https://timestamp.example.com
     roots: |
       -----BEGIN CERTIFICATE-----
       …
       -----END CERTIFICATE-----
   ```

2. **Make a key**, and add the public half it prints to your signer record.

   ```bash
   provenance sign keygen
   ```

3. **Commit, then sign your own record.** The first signature founds the
   ledger, and is the only one that approves its own signer.

   ```bash
   provenance sign PER-0001 --meaning approved --role quality
   ```

4. **Approve the configuration**, then commit `.signatures/`.

   ```bash
   provenance sign --configuration
   ```

5. **Keep a copy of the founding entry's hash outside the repository.**
   `validate` prints it, and every exported page names it. Someone who
   replaced the whole ledger with another would have a different one.

To add a signer, commit their record and have someone in the `approved_by`
role sign it.

## Sign records

`sign` reads what is committed, so commit first.

| To sign | Run |
| --- | --- |
| Some records | `provenance sign REQ-0001 VER-0002 --meaning approved --role quality` |
| What changed on this branch | `provenance sign --changed-since main --meaning approved --role quality` |
| Everything | `provenance sign --all --meaning approved --role quality` |
| A removal | `provenance sign --removed REQ-0009 --meaning approved --role quality` |
| The configuration | `provenance sign --configuration` |

Before it asks for your passphrase, `sign` lists each record and what
changed in it since it was last signed. One signature can cover many
records, and each is then judged by itself: editing one leaves the rest
signed.

Approving a record can change a document that lists what is approved.
`--all` and `--changed-since` leave such a document out and name it: commit,
then sign it by itself.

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

`provenance validate` checks every signature at the merge gate.
`provenance sign verify` lists them:

```text
97e13db6121b  2026-12-26T01:18:41Z  J. Alvarez (PER-0001)  approved as quality
  REQ-0001: counts
  VER-0001: content changed
```

| `validate` reports | Severity | When |
| --- | --- | --- |
| `signature/entry` | error | A signature file was edited, forged, or follows one that is gone |
| `signature/configuration-unapproved` | error | The configuration changed since it was approved, naming the files |
| `signature/unsettled` | error | A record's own signatures change what it shows, so none can hold |
| `signature/not-counted` | warning | A valid signature that doesn't count, and why, such as a role its signer didn't hold |

The exported site prints each signature's name, date and time, meaning and
role on the pages it covers.

You can check a ledger without Provenance too. The
[design](https://github.com/dynamatt/provenance-ddf) (DES-0040) gives the
format in full and a short program that needs only Python.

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
