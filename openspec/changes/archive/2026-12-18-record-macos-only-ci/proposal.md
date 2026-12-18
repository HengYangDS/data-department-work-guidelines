# Proposal: record-macos-only-ci

## Why

On 2026-11-25 the department head chose that CI runs only on ARM macOS (commit `3a1c5618`),
and `.config/ci/verification.toml` restates that choice in a comment. The reason and the
alternatives stay only in the archived design of Change `run-ci-on-arm-macos`, kept at
`v10.3.0`, and the revisit condition and the consequence for the Linux lock entries are
recorded nowhere in the current tree. The locked Mise configuration still pins ETHOS archives
for `linux-arm64` and `linux-x64` (`.config/mise/mise.lock`), which no CI job installs:
`mise lock` verified their provenance when the lock was written and an install checks them at
install time, but CI does not. The archived Change `ethos-github-pin` recorded that limit as
unproved. The [decision register](../../../../docs/decisions/README.md) is where a lasting choice
keeps its reason, so the choice enters there.

## What Changes

- New decision record `docs/decisions/dr-0009-ci-runs-only-on-macos.md` states the choice that
  CI runs only on ARM macOS on both Forges, the alternatives rejected (self-hosted GitHub
  runners; GitHub Linux legs; a GitLab Linux runner), what it means for the Linux lock entries,
  and when to revisit it.
- `docs/decisions/README.md` lists DR-0009 in its table.
- `CHANGELOG.md` records the record under `Unreleased`.
- No other tracked file changes: CI parameters, generated CI files, the lock and the
  specifications stay as they are.

## Capabilities

### New Capabilities

None. No specification is introduced (`skip_specs: true`).

### Modified Capabilities

None. `openspec/specs` was searched on 2026-12-18: `guidance-discovery` (six requirements),
`publication` (four) and `verification` (two) hold the repository's stored requirements.
`verification`'s "Verification is installed ETHOS's full proof" asks the full host graph to
verify each pushed head on each Forge, which the macOS job on each Forge does; the record
states a choice and its limits without contradicting or narrowing any requirement.

## Work duties

None. The Change records a choice already in force and alters no duty of a member or an Agent.
Searched `docs/` for any statement about CI platforms or the lock's platforms and found none, so
the charter and its topics state no rule on these files. One rule these edits act under is the
decision-record form owned by installed ETHOS, which `docs/decisions/README.md` links and
[Make a change](../../../../CONTRIBUTING.md#make-a-change) step 4 points to; it is obeyed and not
restated. Other rules on the same acts, named as examples, are Make a change step 4 (front
matter and width), step 5 (`Unreleased` Changelog entries), and the index rules stated in
`docs/decisions/README.md`.

## Impact

A reader of the decision register can find why CI runs only on macOS and what is unproved about
the Linux lock entries. Every changed file is documentation.

Compatibility: no breaking change. No behavior, configuration, specification or generated file
changes; only the decision register, its index and the Changelog gain text.
