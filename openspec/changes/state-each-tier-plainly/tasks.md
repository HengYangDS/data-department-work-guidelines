# Tasks

## 1. Tiers

- [x] 1.1 State each tier in one line in the department head's wording (design D1); the table's
      rows read S, A "already fully/partly shows the capability of the grade above", B, C, D
      "largely/partly/not competent at their own grade"
- [x] 1.2 Remove How a Period Is Read and Evidence for a Tier, and cut Assess Fairly to its
      principles (D2, D3); `rg -n "how-a-period|evidence-for-a-tier" docs` finds none
- [x] 1.3 Fix the leftovers (D4): the next step from B, A, S and the chief grade, and from C or D
      in one clause; the attempt and the willingness rule without S; promotion without "a single
      high score"; the charter's example; `rg -n "gives no S|single
      high score|reading S" docs/grow.md` finds none

## 2. The work score

- [x] 2.1 Remove Use Scores with Care, make the scales two, and update the opening, `canonical_for`,
      the charter's topic list and the pointer in `docs/evolve.md` (D5); `rg -n -i "work score"
      docs` finds none
- [x] 2.2 Move the full-cycle definition to Promotion, after the entry bullets and without the cycle
      of a responsibility (D4, D5)

## 3. Record and verify

- [x] 3.1 Correct the previous Change's Changelog entry (D6) and the earlier count of
      decision-owner sentences (D4), and add entries under `Unreleased` for the removals and the new
      tiers, naming the old anchors
- [x] 3.2 `mise run check` and `openspec validate state-each-tier-plainly --strict` pass on the lane

## Workflow follow-up

- After landing, tell the `architecture-publications` session that the tiers' meaning changed, the
  work score is gone and How a Period Is Read and Evidence for a Tier left the page.
