## Why

On 2 December 2026 the owner decided that the preamble of every governed changelog names Keep a
Changelog and Semantic Versioning by name with unversioned links, in one sentence ETHOS declares
once, and that no entry records a switch of format version. ETHOS 0.2.0-beta.14 holds that sentence
in its repository paradigm and reports a `changelog-preamble` gap. This repository's preamble names
both conventions with unversioned links but in its own words ("This file follows … and editions
follow …"), so the report names the gap on every head.

## What Changes

- The Changelog states the one sentence ETHOS declares — `The format follows
  [Keep a Changelog](https://keepachangelog.com/), and versions follow
  [Semantic Versioning](https://semver.org/).` — in place of "This file follows … and editions
  follow …". The repository's own paragraphs about release states, branch editions and SemVer stay
  as they are; the requirement keeps local sentences around the declared one.
- The unreleased entry that says the file now follows Keep a Changelog 2.0.0 goes: the owner's
  decision says no entry records a switch of format version. No released entry is rewritten.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The structure of the changelog, its entries and the content of the guidelines stay as they
are; only the preamble's wording changes, so `.openspec.yaml` sets `skip_specs: true`.

## Impact

`CHANGELOG.md` alone. No guideline, test, gate or CI file changes. `tasks.md` is the sole progress
ledger.

Out of scope: the format version the repository follows (the paradigm owns it), the released
entries, and every other governed repository's preamble.
