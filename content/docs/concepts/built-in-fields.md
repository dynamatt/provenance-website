---
title: "Built-in fields"
description: "Every name Provenance gives each entity itself, beside the fields a schema declares, in one list."
---

Besides the fields its schema declares, every entity has names Provenance
gives it: its ID and type, lists derived from its Markdown and its git
history, and the keys templates see. This page lists them all. A field a
schema declares must not use any of the lower-case names below.

## In conditions, formulas and sorting

| Name | What it is | From | Read by |
| --- | --- | --- | --- |
| `id` | The entity's ID, as its frontmatter or its CSV row writes it | The entity file | Conditions; a query block's `order_by` |
| `type` | The entity's own type. `equals` compares it exactly; `is_a` includes the types extending it | The entity file | Conditions |
| `code_blocks` | The entity's fenced code blocks, one row per block: `language`, `line` | The Markdown body | Conditions. See [Other fenced blocks]({{< relref "docs/concepts/documents#other-fenced-blocks" >}}) |
| `changes` | The entity's changes in git, one row per change to its values, newest first: `commit`, `date`, `author`, `subject`, `kind`, `fields` | Git history | Conditions, formulas and query fields. See [What changed when]({{< relref "docs/concepts/rules#what-changed-when" >}}) |
| `last_changed` | The newest row of `changes`, read as one item, as in `last_changed.date` | Git history | Conditions, formulas and query fields |
| `signatures` | The electronic signatures that count for the entity's content, one row each: `signer`, `date`, `time`, `meaning`, `role`, `commit`, `commit_in_history` | `.signatures/` | Conditions and formulas. See [Signing]({{< relref "docs/concepts/signing#approved-means-signed" >}}) |

`changes`, `last_changed` and `signatures`' `commit_in_history` read the repository's git history, so a
project that names them needs the whole history: in CI, check out with
`fetch-depth: 0`. A project that never names them runs anywhere.

A schema that declares a field or `reverse_name` called `code_blocks`,
`changes`, `last_changed` or `signatures` is an error. Don't name a field `id`, `type`
or `body` either: those are the entity's own keys.

## Inside a built-in list

| Name | Where | Meaning |
| --- | --- | --- |
| `body` | A value of `changes[].fields` | The change edited the Markdown body |
| `id` | A value of `changes[].fields` | The change renamed the entity's ID; its history continues ([Identity and renaming]({{< relref "docs/concepts/identity-and-renaming" >}})) |
| `added`, `changed` | Values of `changes[].kind` | The change that added the entity, and every later one |

## Not field names

| Syntax | Meaning |
| --- | --- |
| `^name`, `^^name` | Inside a sub-query, a field of the entity one or two levels out. See [What a condition can read]({{< relref "docs/concepts/documents#what-a-condition-can-read" >}}) |
| `from: any` | Every entity type, in a query's `from:` |
| `from: removed` | Entities that were signed and are gone: `identity`, `id`, `type`, `signatures`. See [Signing]({{< relref "docs/concepts/signing#approved-means-signed" >}}) |
| `from: commits` | The repository's commits. See [Signed commits]({{< relref "docs/concepts/signing#signed-commits" >}}) |

## In templates

A template sees an entity's declared fields by their names, such as
`.verified_by`. The keys Provenance adds are capitalised. Field names are
always lower-case, so these never clash with a field:

| Key | What it is |
| --- | --- |
| `.ID`, `.Type` | The entity's ID and type name |
| `.Body` | The Markdown under the frontmatter, or the field declared `body: true` |
| `.Resolved` | `true` for an entity that exists. See [Templates]({{< relref "docs/concepts/templates" >}}) |
| `.LastChangedSHA`, `.Revisions` | The page's git stamps |
| `.Citations` | What the page cites, on the entity the page is about |
| `.Signatures` | The signatures that count for its content, newest first. See [Templates]({{< relref "docs/concepts/templates#signatures" >}}) |
| `.File` | The file the entity is written in: `.Path`, and `.Line`, where its ID is written |

A template reads `changes` and `last_changed` through a calculated field,
such as `changed_on: last_changed.date`, not by name. See
[Calculated fields]({{< relref "docs/concepts/calculated-fields" >}}).
