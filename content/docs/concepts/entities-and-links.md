---
title: "Entities and links"
description: "How versioned entities and typed relationships form a traceability graph."
aliases: ["/docs/concepts/records-and-links/"]
---

## Entities

Requirements, design descriptions, risks, and verification evidence are
represented as entities in the project repository. Entities are plain-text
files with structured metadata, so their content can be reviewed and changed
through the same version-control workflow as other project artifacts.

Each entity file is named by the entity's identity, twelve hex digits such
as `REQ/3f9a1c07b2e4.md`, which stays the same when its ID is renamed.
`provenance new Requirement` writes a new one. See
[Identity and renaming]({{< relref "docs/concepts/identity-and-renaming" >}}).

### Ignoring folders

Any Markdown file whose frontmatter has an `id` and a `type` is an entity,
wherever it is. To keep Provenance out of a folder, such as drafts or notes
that are not part of the design history file, list it under `ignore` in the
repository's `.component` file:

```yaml
code: NEURO
name: Neurostimulator
ignore:
  - drafts
  - docs/archive
```

Each folder is written from the repository root with forward slashes. An
ignored folder, and every folder inside it, is never read: `validate`,
`export`, `fmt`, `diff` and `verify` find no entities there, report no
problems there, and a commit's changes to it are not changes to any entity.
A path outside the repository stops every command with exit code 2.

## Schemas

Schemas define the fields and entity types a project uses. The product's
design goal is to keep those definitions in the repository rather than
hard-code a fixed set of entity types into the service. This lets a team
evolve its model through reviewed repository changes.

## Typed links

Links express relationships between entities, such as a requirement being
addressed by a design entity or verified by test evidence. Following these
links forms a traceability graph across the project's design-control
artifacts.

[Writing a schema]({{< relref "docs/concepts/schema" >}}) describes the schema
files, their field types, and how links and lists are declared. The
validation rules are still under development.
