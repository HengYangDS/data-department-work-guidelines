## Context

See proposal.md for why the edition is cut now. The release contract in
`docs/governance/change-and-release.md` keeps notes under `Unreleased` until the cut, allows one
untagged dated heading while the release-cut source is committed and proved, and requires the
selected Forge's source jobs at that exact commit before the annotated tag is signed. Installed
ETHOS admits the tag only when it matches committed `VERSION` and the Changelog has that version's
entry.

## Goals / Non-Goals

**Goals:**

- One dated `[10.2.0]` entry that a member can read as the edition's notes.

**Non-Goals:**

- Changing guidance, specifications or checks.
- Rewriting earlier editions' notes.

## Decisions

- **A minor edition.** The two rules are compatible additions: they add what hiring may weigh and a
  duty of the decision owner, and remove or narrow nothing, so the release contract gives a minor
  edition.
- **Keep the notes as written, under Changed.** The two entries under `Unreleased` were checked
  against the landed growth page and the work-practice specification on 2026-11-28 and are true of
  the edition. Earlier minor editions (10.1.0, 9.2.0) record rule additions under Changed too.

## Risks / Trade-offs

- [A note becomes stale between this cut and the tag] → The tag follows the landed source of this
  Change only; any later change opens a new `Unreleased`.
