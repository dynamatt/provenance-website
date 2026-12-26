---
title: "Identity and renaming"
description: "Every entity keeps one identity for life, from its file's name, so its ID can be renamed without losing its history."
---

An entity has two names:

| | What it is | Who uses it |
| --- | --- | --- |
| **ID** | `REQ-0005`, written in the file's `id:` | People and links: `[[REQ-0005]]`, `implements: [REQ-0005]` |
| **Identity** | Twelve hex digits, from the file's name | History, export stamps, `diff` and [signatures]({{< relref "docs/concepts/signing" >}}) |

Because history follows the identity, renaming an ID keeps the entity's
revision history and leaves stale evidence stale. A link is compared as
its target's identity, so renaming a target is no change to the entities
that link to it.

## Where the identity comes from

| File name (without `.md`) | Identity |
| --- | --- |
| Twelve lower-case hex digits, such as `3f9a1c07b2e4` | The name itself |
| Anything else, such as `REQ-0005` | The first twelve hex digits of the SHA-256 of `provenance-identity-v1`, a NUL byte and the name |

Nothing is stored and anyone can recompute it. The folder doesn't matter:
it only groups a type's files. A row of a CSV file has no file of its own,
so its identity is its ID.

## New entities

```bash
provenance new Requirement --title "Lead impedance is measured"
```

writes `REQ/3f9a1c07b2e4.md` with the next ID in the series, in canonical
form, and prints its path. The name hashes the file's contents, HEAD and
your git user, so two people adding a requirement on two branches never
write the same file, and git merges both.

| Flag | Meaning |
| --- | --- |
| `[id]` | The ID to give it, instead of the next. Required for a type with manual IDs. |
| `--title` | The title field's value. |
| `--dir` | The folder, instead of the type's `id_prefix`. |

A type with `abstract: true` or a `source:` has no files to write, so
`new` refuses it.

## Naming files with fmt

`provenance fmt` names every entity file by its identity:

- a file not yet committed, by its contents;
- a committed file named otherwise, such as `REQ-0005.md`, by the hash of
  its name, so its identity doesn't change.

So a repository from before identities gets its new names from one
`provenance fmt --all`, each a 100% rename to git, and its history is
unchanged. `fmt --check` lists each file not named by its identity.

Renaming a file by hand gives its entity a new identity, and its history
starts again. `validate` warns of it (`content/identity-changed`) until
the file has its old name back or is committed.

## Manual IDs

For a type people refer to by name, such as severity levels, let authors
write the ID:

```yaml
type: SeverityLevel
ids: manual
fields:
  - name: label
    type: string
```

A manual ID is lower-case letters, digits and hyphens, starting with a
letter, such as `critical`, and is never twelve hex digits. A type with
`ids: manual` has no `id_prefix` and no `source:`. Subtypes inherit it
unless they set `ids: auto`.

## Renaming an ID

```bash
provenance rename REQ-0003 REQ-0010
provenance rename REQ-0003 --next
```

rewrites the entity's `id:` and every structured reference to it, in
place, so nothing else in a file changes:

- links in frontmatter and in list rows;
- `[[REQ-0003]]`, `[[REQ-0003#tag]]` and `![[REQ-0003]]` in Markdown;
- condition values in query blocks, rules and schema query fields.

It writes the files and commits nothing: review the change with
`provenance diff`, which shows the entity as renamed, and commit it
yourself. No file is renamed, since the identity stays the same.

### What stops it

Nothing changes, and the command lists what needs a decision and exits `1`,
when the ID is also written where Provenance doesn't read it as a
reference:

| Found | Flag |
| --- | --- |
| Plain text: prose, comments, code | `--include-text` rewrites it, `--skip-text` leaves it |
| A CSV file, which Provenance never writes | `--include-csv` rewrites it |
| A reference whose meaning can't be told (below) | `--leave-ambiguous` leaves it |

`--check` changes nothing and lists what would change.

### Duplicate IDs after a merge

Two branches can each add `REQ-0004`. Fix it on the branch, before the
merge, with a number free on both:

```bash
provenance rename REQ-0004 --next --against main
```

On a pull request's merge commit, `validate` reports `content/duplicate-id`
naming each side's file and identity, and the command to run:

```text
REQ/1c207f117724.md:2: error [content/duplicate-id] duplicate entity ID REQ-0004,
  merged from both sides: … rename the branch's: provenance rename 1c207f117724 --next
```

Once both are merged, name the entity by its identity. Each reference is
renamed when it meant that entity on the side of the merge that wrote it,
found by blame through the merge. A reference already there before either
entity existed meant neither and stays. One written in the merge commit,
after it or not yet committed is ambiguous, and is listed.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Renamed, or nothing to change with `--check` |
| `1` | Something listed to decide, or changes with `--check` |
| `2` | Usage error, unknown entity, an ID two entities share, or a new ID that is taken or not of the type's form |

## Checks

| Check | Severity | When |
| --- | --- | --- |
| `content/duplicate-identity` | error | Two files have one identity, such as a file copied into another folder with its name |
| `content/identity-changed` | warning | A file renamed by hand since HEAD |
| `content/duplicate-id` | error | Two entities have one ID; on a merge commit it names both sides |
