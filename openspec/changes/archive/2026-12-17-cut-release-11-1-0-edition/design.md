## Context

See [proposal.md](proposal.md). [the Changelog](../../../../CHANGELOG.md) holds the 11.1.0 notes
under `Unreleased`; step 3 of
[publishing a release](../../../../CONTRIBUTING.md#publish-a-release) moves them under a dated
heading.

## Goals / Non-Goals

**Goals:**

- `Unreleased` has moved under `## [11.1.0] - 2026-12-17`, so the edition can be proved again,
  tagged and released.

**Non-Goals:**

- Any change to the notes' text, to `VERSION`, or to any other file.

## Decisions

- **One heading line, as 11.0.0's cut did.** `docs: cut 11.0.0` (`0ca79943`) added only
  `## [11.0.0] - 2026-12-11`; the same line with this edition's date keeps the two cuts alike.
- **The date is the release date the head approved.** He answered 「现在发」 on 2026-12-17, and
  the whole edition is released that day.

## Risks / Trade-offs

- [The Changelog's heading and the tag's date could differ if the release slips past midnight] →
  the tag and the Release follow in the same session; if the day changes before they do, the
  heading moves in a new commit before the tag.

## Migration Plan

Add the heading, run the repository's check and prove this Change's head, land it on `dev`,
then follow steps 3 to 5 of publishing a release: publish `dev` and `main` to each peer, tag
`v11.1.0`, create each peer's Release and run the link gate.
