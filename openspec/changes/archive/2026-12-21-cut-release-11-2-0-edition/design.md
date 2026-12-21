## Context

See [proposal.md](proposal.md). [the Changelog](../../../../CHANGELOG.md) holds the 11.2.0 notes
under `Unreleased`; step 3 of
[the release guide](../../../../docs/guides/publish-a-release.md#publish-a-release) moves them under
a dated heading. The department head said 「不要等，能做的现在做」 on 2026-12-21 (O28 in
`build/evidence/owner-words.md`); the record marks its reading as likely and not yet restated to
the head, and that reading admits the `main` push, the tag and the Release now.

## Goals / Non-Goals

**Goals:**

- `Unreleased` has moved under `## [11.2.0] - 2026-12-21`, so the edition can be proved again,
  tagged and released.

**Non-Goals:**

- Any change to the notes' text, to `VERSION`, or to any other file.

## Decisions

- **One heading line, as 11.1.0's cut did.** The 11.1.0 edition Change's cut (`7be55bbb`) added
  only `## [11.1.0] - 2026-12-17`; the same line with this edition's date keeps the two cuts alike.
- **The date is the release date.** The whole edition is to be released on 2026-12-21, the day
  `VERSION` became 11.2.0.

## Risks / Trade-offs

- [The Changelog's heading and the tag's date could differ if the release slips past midnight] →
  the tag and the Release follow in the same session; if the day changes before they do, the
  heading moves in a new commit before the tag.

## Migration Plan

Add the heading, run the repository's check and prove this Change's head, land it on `dev`,
then follow steps 3 to 5 of publishing a release: publish `dev` and `main` to each peer, tag
`v11.2.0`, create each peer's Release and run the link gate.
