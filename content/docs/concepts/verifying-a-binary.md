---
title: "Verifying a binary"
description: "Show that a Provenance binary is a release's, untouched: with the binary itself, or with nothing of Provenance's."
---

A Provenance binary's SHA-256 is its validation identity: the version you
validated is the file with that hash. Each release publishes, beside its
binaries:

| Asset | What it is | Checked with |
| --- | --- | --- |
| `SHA256SUMS` | The SHA-256 of every binary, one line each | `sha256sum -c` |
| `SHA256SUMS.minisig` | The manifest's signature by a Provenance release key (ed25519, minisign format) | `minisign -V`, `provenance verify artifact` |
| Build provenance attestation | GitHub's record of the workflow run that built each file | `gh attestation verify` |

The hash proves a file is the one the manifest lists; the signature and the
attestation prove the manifest is the release's. Releases before the first
signed one have `SHA256SUMS` only.

```text
binary ──sha256──▶ SHA256SUMS line ──signature──▶ release key
                         │                          (built in, or --key)
                         └── names the release in its trusted comment
```

## With Provenance

```bash
provenance verify artifact
```

```text
this binary is provenance-linux-amd64 of <version>
sha256:    <64 hex digits>
signed by: key <key ID> (built in)
```

It hashes the running binary, downloads its release's `SHA256SUMS` and
signature from GitHub, checks the signature against the release keys built
into the binary, and finds the hash. It never runs the file it checks.

| To check | Add |
| --- | --- |
| Another file, such as a download | `--path provenance-windows-amd64.exe` |
| Against another release | `--release <version>` |
| With no network | `--manifest SHA256SUMS` (the signature beside it, or `--signature`) |
| With a key you hold apart from the binary | `--key release.pub` (a minisign public key file, or its base64 line) |
| From a script | `--json` |

A binary checking itself proves less than it seems: a tampered binary can
carry a tampered key. An auditor who wants an independent check keeps the
release's public key, from [Release keys](#release-keys) below, and passes
it with `--key`, or uses the tools below.

| Exit code | Meaning |
| --- | --- |
| `0` | The file is the release's |
| `1` | It isn't, or can't be shown to be: not in the manifest, another release's manifest, a key not trusted, a bad or missing signature, a development build, no such release |
| `2` | A tool or usage error, such as no network: the message suggests `--manifest` |

A development build, one whose version isn't a release's, has no release to
download, so it fails unless you give a manifest.

## Without Provenance

Every check can be repeated with common tools.

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

```bash
minisign -Vm SHA256SUMS -P RWRFuN2o1NalOKsOZJmNVGIrHB3xJ1PBvnfi5tkRxsOpR4C+IV1ISYMk
```

minisign prints the trusted comment, `provenance <version> SHA256SUMS`:
check that it names the release you downloaded, so one release's manifest
can't stand in for another's.

```bash
gh attestation verify provenance-linux-amd64 --repo dynamatt/provenance
```

## Release keys

| Key ID | Public key (`minisign -P`) | Signs |
| --- | --- | --- |
| `38A5D6D4A8DDB845` | `RWRFuN2o1NalOKsOZJmNVGIrHB3xJ1PBvnfi5tkRxsOpR4C+IV1ISYMk` | The first signed release onwards |

The same key is built into the binary and kept in the
[repository](https://github.com/dynamatt/provenance/tree/main/internal/artifact/keys)
as `38A5D6D4A8DDB845.pub`. Copies published in separate places let you
check them against each other: if they differ, don't trust either. Save it
as a minisign public key file to pass with `--key` or `minisign -p`:

```text
untrusted comment: provenance release key 38A5D6D4A8DDB845
RWRFuN2o1NalOKsOZJmNVGIrHB3xJ1PBvnfi5tkRxsOpR4C+IV1ISYMk
```

Release keys sign releases only, never design records; they are not
people's keys. The private key is held by the release workflow, in a
protected environment only the publish job enters, and never leaves it.
A key's public half is built into the binary, so a new key is built in a
release before the old one is retired. Every build of Provenance signs its
manifest with a throwaway key and checks it, so signing is tested on every
change, not only at release.
