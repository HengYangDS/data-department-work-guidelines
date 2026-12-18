# Design: record-macos-only-ci

## Context

The choice and the gap are stated in the proposal. The record's form is owned by installed
ETHOS's `docs/governance/docs-registry.md`, section "Decision records", which
`docs/decisions/README.md` links at the locked release; DR-0008 is the latest record and its
shape is followed. The repository's visibility was read on 2026-12-18 with
`gh api repos/HengYangDS/data-department-work-guidelines`, which reports it public; the record
names the API's answer rather than the command, because a decision record holds no executable
invocation.

## Goals / Non-Goals

- Goals: the choice, its rejected alternatives, its consequence for the Linux lock entries and
  its revisit condition live in the decision register, reachable from `docs/decisions/README.md`.
- Non-Goals: no change to `.config/ci/verification.toml`, the generated CI files,
  `.config/mise/config.toml` or `mise.lock`; no change to a specification or a topic; no
  restatement of the record form.

## Decisions

- The record keeps CI on macOS only. Adding GitHub Linux legs is an alternative rejected in the
  record, not a change this Change makes: the two Forges would then verify different platforms,
  branch protection would not require the new checks, and the Linux jobs were among those the
  department head cut on 2026-11-25.
- The record's `date` is 2026-11-25, the day the department head made the choice (commit
  `3a1c5618`); the form gives `date` the day of the decision. The record enters the tree on
  2026-12-18 through this Change, and its Context and Evidence sections state both days.
- `current_owner` is `../../.config/ci/verification.toml`: it declares the runners both Forges
  select and states the choice in its comment, so it owns the current behavior. The lock's
  platform list stays owned by `.config/mise/config.toml`, which the record names.
- The Linux lock entries stay: they serve contributors' installs on Linux; `mise lock` verified
  all three platforms' provenance when the lock was written, and `mise install --locked` checks
  their attestation at install time. The record names that no CI job exercises them.

## Risks / Trade-offs

- [The record fixes a choice the department head may later reverse] → a later record supersedes
  it through its `superseded_by` relation, in the Change that takes the new choice.
- [A Linux-only failure in the lock or the proof can go unnoticed until someone installs or runs
  the proof on Linux] → the record names that consequence and its revisit condition, and an
  install on Linux still checks the archive against the release's attestation.
- [The front matter's date is earlier than the commit that adds the file] → the form asks for
  the day of the decision, and the body states the day the record was written.

## Migration Plan

One commit adds the record, its index row and the Changelog entry; reverting it removes them.
The docs-registry check reads the record; nothing else does.
