# Design

## Context

See `proposal.md` — Why. The items come from the 2026-12-31 diagnosis
(`build/evidence/diagnosis-20261230/brainstorm-host-opportunities.md`, opportunities 4 and 6,
and the guide cross-references), which the department head asked be all carried out on
2026-12-31: 「现在能做的，全部都做」.

## Goals / Non-Goals

**Goals:**

- One page, the request register, names every local interim hold with its file, its exit and
  when the exit is checked.
- A guide's step is a heading, so a link to it survives an inserted step.
- The evidence line is stated once, beside the step that writes it.

**Non-Goals:**

- Moving the holds themselves; both wait on installed ETHOS or the shared prose check.
- Changing the host backup so that it covers `build/evidence/`; that is a host setting, not
  a repository one.
- Numbering `docs/guides/publish-a-release.md`'s own steps into sections; its steps are not
  cited by number from another page after this change.

## Decisions

### 1. Interim holds in the request register

The register already says what waits on ETHOS and what this repository removes when it ships.
A hold that waits on no request belongs on the same page so a reader looks in one place. The
table gives each hold its file, its exit and the moment it is checked: the review cycle for
the spelling increment, each move of the locked ETHOS release for the `skills` gate. The file
that carries the hold keeps one comment pointing at the table; the general condition in
`openspec/specs/verification/spec.md` stays a rule and is not repeated in the table.

### 2. Steps as sections, references by anchor

A numbered step's anchor changes when another step is inserted before it, while a heading's
anchor is its text. The three guides with the cited steps become `##` sections. The heading
text is the step's own lead phrase, so the wording changed only where the bold lead-in and
the following sentence become a heading and a paragraph.

### 3. Evidence line

The land guide's first section already sends evidence to the main checkout's
`build/evidence/CHANGE/` from the start. One sentence adds the retention boundary: evidence
stays while its Change is the current evidence owner, and the Change's tracked record keeps
what a later maintainer needs beyond that. The host backup's coverage is not promised here.

## Risks / Trade-offs

- Anchor links break if a heading is renamed; the `markdown-links` gate checks that every such
  link resolves.
- The 2026-12-31 retrospective recorded that the host's kopia backup does not cover this
  repository's `build/evidence/`; the sentence says only what the repository promises and does
  not claim backup coverage.
