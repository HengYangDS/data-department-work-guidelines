## Context

See proposal.md for why the edition is cut now. The release contract in
`docs/governance/change-and-release.md` keeps notes under `Unreleased` until the cut, allows one
untagged dated heading while the release-cut source is committed and proved, and requires the
selected Forge's source jobs at that exact commit before the annotated tag is signed. Installed
ETHOS admits the tag only when it matches committed `VERSION` and the Changelog has that version's
entry.

## Goals / Non-Goals

**Goals:**

- One dated `[10.3.0]` entry that a member can read as the edition's notes.

**Non-Goals:**

- Changing guidance, specifications or checks.
- Rewriting earlier editions' notes.

## Decisions

- **A minor edition.** The rule is a compatible addition: it adds a duty of the authorized owner
  for delegations made from the first period declared after this edition, and changes no grade,
  tier, evidence rule, assessment step, or earlier delegation, so no existing record needs
  migration. The release contract gives a minor edition.
- **Keep the notes as written.** The entry under Added and the entry under Changed were checked
  against the landed growth page and the work-practice specification on 2026-11-30 and are true of
  the edition.

## Risks / Trade-offs

- [A note becomes stale between this cut and the tag] → The tag follows the landed source of this
  Change only; any later change opens a new `Unreleased`.
