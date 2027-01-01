# Design

## Context

See [proposal.md](proposal.md). [the Changelog](../../../../CHANGELOG.md) holds the 11.6.0 notes
under `Unreleased`; step 3 of
[the release guide](../../../../docs/guides/publish-a-release.md#publish-a-release) moves them under
a dated heading. The department head asked on 2027-01-01 to publish edition 11.6.0.

## Goals / Non-Goals

**Goals:**

- `Unreleased` has moved under `## [11.6.0] - 2027-01-01`, so the edition can be proved again,
  tagged and released.

**Non-Goals:**

- Any change to the notes' text, to `VERSION`, or to any other file.

## Decisions

### 1. One heading line and a blank line

The earlier edition Changes' cuts added only the dated heading and a blank line under
`## [Unreleased]`; the same edit with this edition's date keeps the cuts alike.

### 2. The date is the release date

The edition is cut and released on 2027-01-01, the day after `VERSION` became 11.6.0.

## Risks / Trade-offs

- The Changelog heading and the tag's date could differ if the release slips past midnight → the
  tag and the Release follow in the same session; if the day changes first, the heading moves in
  a new commit before the tag.
