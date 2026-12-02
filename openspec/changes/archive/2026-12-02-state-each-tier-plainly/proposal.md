# Proposal

## Why

The tier definitions in grades, tiers, and growth (`docs/grow.md` at `54abe1ee`) are hard to read:
each row of the tier table is one long sentence that refers to "the item that the next grade's 'What
the grade shows' adds to the member's own row", and how a period is read is spread over three
sections of conditions, counts, steps and exceptions. The page also offers a five-level score for
one piece of work that no tier or promotion depends on, and evidence counts for A that are hard to
check.

On 2026-12-02 the department head asked for each tier to be said by its essence, in plain words,
without scales that measure nothing a decision uses, and gave the wording of each tier: S already
fully shows the capability of the grade above, A partly; B is largely competent at the member's own
grade, C partly, D not. They held that the tiers state principle and that the means of measuring
them do not belong in these guidelines, and chose to keep only the principles of assessment. The
requests and answers are recorded in `build/evidence/retrospectives/2026-12-02.md` (from "Tier
wording, 14:11"), with the drafts and reports they answered in `build/evidence/grow-tiers/`.

## What Changes

- **Tiers:** the table states each tier in one line, in the department head's wording. The old tests
  go: the counted requirements and accepted and used results of B, C and D; A's next-grade item
  shown in two pieces of work with users' records of value; S's one delegated responsibility carried
  for a full cycle with users' records of value.
- **Removed:** How a Period Is Read and Evidence for a Tier; the procedure of Assess Fairly, which
  keeps its principles; the coaching after a C and the terms of an improvement period, which the
  next step now names in one clause; the work score (Use Scores with Care and its five levels), so
  "Three Scales" becomes "Two Scales".
- The next step from B or A is the capability of the grade above not yet shown, and from S a
  responsibility of the grade above on the way to promotion. The attempt before a delegation and the
  willingness and ability rule stop naming S; promotion stops naming a single high score; the
  charter's example of a rule that binds a role quotes a sentence that remains; the page's opening,
  its `canonical_for`, the charter's topic list and the pointer left in practice and evolution stop
  naming work scores; the full-cycle definition moves to Promotion, without the cycle of a
  responsibility.
- The Changelog records the removals and the new definitions; the previous Change's entry stops
  saying that Use Scores with Care moved to this page, and an earlier entry counts three
  decision-owner sentences instead of five.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for `tier`, `score`, `work score`,
`assess`, `improvement period` and `grade`; no requirement names a tier, a work score, their
definitions or the assessment procedure.

## Duties

- **Altered:** what each tier means (`docs/grow.md#tiers-performance-at-ones-own-grade`); the next
  step from B or A is the capability of the grade above not yet shown, from S a responsibility of
  the grade above on the way to promotion, and from C or D coaching and an improvement period,
  without set terms.
- **Removed:** "If scoring is used, you should define its levels, observable behavior, and purpose"
  and keeping a five-level review's meaning stable (Use Scores with Care); every rule of How a
  Period Is Read, including the two further conditions for D and "S does not require A"; A's
  evidence count, S's three named records and the should on reproducible evidence (Evidence for a
  Tier); the decision owner's duties to declare a period's terms first, confirm, record and tell a
  tier and publish the agreement rate, and the statement of how pay and sanctions use a tier; the
  assessors' steps; the member's review on request; citing a tier only with its period, scope and
  record; assessing each period afresh; never computing a tier automatically (Assess Fairly); the
  department's duties to set a goal and a coach after a C and to agree an improvement period on set
  terms, and the statement that the member keeps the grade after a C.
- **Unchanged:** the same tier for the same grade and evidence; reading against one's own grade, not
  others; no quota; the decision owner and two assessors; who sees a tier; delegation only on shown
  willingness and ability; promotion's own evidence; hiring.

## Impact

- `docs/grow.md`, `docs/charter.md`, `docs/evolve.md`, `CHANGELOG.md`.
- Version: what a tier means changes and normative duties are removed, which is incompatible under
  "Versions follow the compatibility of the public surface" (`openspec/specs/publication/spec.md`),
  so the release that carries it takes a major increment. The department head settles the release.
- `architecture-publications` maps tier terms to `docs/grow.md` (`publications/ddwg/concepts.md`
  lines 40 to 44, read 2026-12-02) and is told after landing; the two films pin by commit.
- Out of scope: the grade rows, the willingness and ability rule apart from its mention of S, the L0
  attempt apart from its mention of S, promotion's entry evidence, and hiring.
