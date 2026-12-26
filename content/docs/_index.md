---
title: "Documentation"
description: "Product concepts and guidance for Provenance."
---

Provenance is a git-native design control platform for medical device teams.
This documentation describes its product model and intended workflows.

## Release status

Provenance is pre-release and under active development. The current alpha
release, `v0.2.0-alpha`, exports a design history file as a website and
validates it at the merge gate with built-in checks and the project's own
rules. The
[CLI reference]({{< relref "docs/cli" >}}) lists the full planned command
surface, with each command marked until it is implemented. Validated
procedures will be published when the corresponding product capabilities
are ready. The material here is
orientation, not a validated procedure or regulatory advice.

## Start here

- [Getting started]({{< relref "docs/getting-started" >}}): current project status
  and where to follow development.
- [Core concepts]({{< relref "docs/concepts" >}}): entities, schemas, and typed links.
- [Writing a schema]({{< relref "docs/concepts/schema" >}}): entity types, enums, records and field types.
- [Documents and query blocks]({{< relref "docs/concepts/documents" >}}): compose documents from live entities.
- [Calculated fields]({{< relref "docs/concepts/calculated-fields" >}}): values computed from a formula, such as risk ratings.
- [Exporting the DHF]({{< relref "docs/concepts/exporting" >}}): scoped exports, provenance on every page, images and captions.
- [Templates]({{< relref "docs/concepts/templates" >}}): change how the exported website looks.
- [Rules]({{< relref "docs/concepts/rules" >}}): checks written as queries, run by `validate` at the merge gate.
- [Signing]({{< relref "docs/concepts/signing" >}}): electronic signatures on records, and signed commits.
- [Compliance responsibilities]({{< relref "docs/concepts/compliance-responsibilities" >}}): what stays with your organisation, with templates.
- [Cookbook]({{< relref "docs/cookbook" >}}): recipes for common patterns, such as a glossary.
- [Workflows]({{< relref "docs/workflows" >}}): the intended design-control lifecycle and its current release status.
- [CLI reference]({{< relref "docs/cli" >}}): every command, its arguments and flags.
