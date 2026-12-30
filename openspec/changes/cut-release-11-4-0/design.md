# Design

## Context

See `proposal.md` — Why. This Change prepares the edition number; the dated Changelog cut and
the tag follow in the edition Change, as `docs/guides/publish-a-release.md` describes.

## Goals / Non-Goals

**Goals:**

- Set `VERSION` to `11.4.0` and prove, land and publish it through the normal procedure.

**Non-Goals:**

- Cutting `Unreleased` to a dated heading or creating the `v11.4.0` tag; the edition Change does
  these.

## Decisions

### 1. Minor number

The edition adds compatible additions (two reference pages, one Skill reference, two requirements)
and route moves the publication scenario treats as minor.

## Risks / Trade-offs

- None known; a later Change cuts the notes and the tag.
