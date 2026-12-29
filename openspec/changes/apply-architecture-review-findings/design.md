# Design

## Context

See `proposal.md` — Why. The review's five candidates are applied at the files that own each
statement, except the decisions-index candidate, which the ETHOS docs-registry form blocks.

## Goals / Non-Goals

**Goals:**

- Give the guides one stated reader contract and make each opening satisfy it.
- Keep a Changelog entry to the outcome and name the Change for detail.
- Leave one owner for the hosted observation wording.
- Let each rewritten-history JSON name its own fields.

**Non-Goals:**

- Changing `docs/decisions/README.md`: the ETHOS form requires its three columns; Request 22 asks
  ETHOS to derive or check them.
- Rewriting the Changelog entries already under `Unreleased`; the rule applies to new entries.
- Adding a schema validator or a new gate.

## Decisions

### 1. The reader contract lives at the guides index

`docs/guides/README.md` states once that a guide's opening names who runs it and when, what must
already hold, and the state that ends it; each guide's opening is edited to name the missing
parts. The pages keep their procedures.

### 2. New Changelog entries are one outcome sentence plus the Change id

`CONTRIBUTING.md` step 5 states the rule; this Change's own entry is the first to follow it.
Existing `Unreleased` entries stay as recorded.

### 3. Observation wording is owned by `land-and-publish.md`

`publish-a-release.md` step 3 refers to the observation of `land-and-publish.md` step 4 instead of
repeating the command and the meaning of `passed`.

### 4. Each JSON describes its own fields

A `fields` object is added to `rewrite-map.json` and `old-projects.json`; the page links the files
for what each key means and keeps the resolution procedure and the boundary.

## Risks / Trade-offs

- Adding a `fields` key to the two JSON files changes their bytes; no gate or attestation binds
  them, and the page names the same files.
- A reader of the Changelog may still need the proposal for detail; each new entry names the
  Change id so the archived Change can be found.
