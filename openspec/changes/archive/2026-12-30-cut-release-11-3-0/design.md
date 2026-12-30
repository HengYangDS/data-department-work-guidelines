# Design

## Context

See `proposal.md` — Why. This Change prepares the edition number; the dated Changelog cut and
the tag follow in the edition Change, as `docs/guides/publish-a-release.md` describes.

## Goals / Non-Goals

**Goals:**

- Set `VERSION` to `11.3.0` and prove, land and publish it through the normal procedure.

**Non-Goals:**

- Cutting `Unreleased` to a dated heading or creating the `v11.3.0` tag; the edition Change does
  these.

## Decisions

### 1. Minor number

`Unreleased` adds a guide and changes the rules and guides; SemVer minor fits.

## Risks / Trade-offs

- None known; a later Change cuts the notes and the tag.
