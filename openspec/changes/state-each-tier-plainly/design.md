# Design

## Context

See `proposal.md` (Why). On `54abe1ee`, `docs/grow.md` judges with three scales (work score, tier,
grade). The tier table states each tier as a test over requirements, accepted and used results, key
judgments, items the next grade adds, pieces of work and users' records of value; How a Period Is
Read and Evidence for a Tier add counts, full cycles and reproducibility rules; Assess Fairly adds a
five-step procedure and its records; the coaching after a C and the improvement period set terms per
part of the grade. Use Scores with Care, moved here by the previous Change and not yet released,
gives the five-level work score; `docs/evolve.md` keeps its released heading with a pointer. The
department head's definitions fix the content of the five tiers, and their choice of 2026-12-02
fixes which measuring rules leave.

## Goals / Non-Goals

**Goals:** a member reads what each tier means from one line; the page states the principles of
assessment and keeps no means of measuring a tier.

**Non-Goals:** the grade rows, the willingness and ability rule and the L0 attempt (The Next Step),
promotion's entry evidence and hiring keep their content, apart from the leftovers of the old S
named in D4.

## Decisions

**D1. Each tier states its essence, in the department head's wording.** S and A say how fully the
member already shows the capability of the grade above; B, C and D say how far the member is
competent at their own grade: largely, partly, not. The sentences follow the department head's
wording and keep its parallel form; capability is seen through the member's actual work, which the
page's opening already says, so no row repeats "work". The page defines no further term and gives no
test for any tier: the department head holds that the tiers state principle and that measuring them
is not these guidelines' to set. Their explanation of S and A as roughly the grade above's B and C
is not on the page. The table keeps each tier's Chinese and English names; its last column is headed
"The member", so every row is a verb phrase of the same form with a subject for "their".
Alternatives: a test column; a definition of capability as both columns of a grade's row. Rejected:
each turned the tiers into a measure the department head did not ask for, and the second made S ask
more than promotion does (review 2).

**D2. The measuring rules leave; the principles stay.** The department head chose, of three options
put to them, to keep only principles: How a Period Is Read and Evidence for a Tier leave whole;
Assess Fairly keeps the same tier for the same grade and evidence, reading against the member's own
grade and never against others, no quota, the decision owner and two assessors who know the work,
and who may see a tier; its procedure goes. The other two options removed only the first two
sections, or nothing. A tier left without these rules is still read from the member's work, which
the page's opening and Two Scales state.

**D3. The visibility principle is said in one sentence.** "Only the member, the assessors, and the
decision owner see a tier" absorbs the old ban on placing a tier in a file an Agent reads, as "no
one else does, Agents included"; publishing with a name is covered by the same sentence. Computing a
tier automatically went with the procedure.

**D4. Leftovers of the old S and of the removed sections are fixed.** The next step from B or A is
the capability of the grade above not yet shown; from S, which already shows it, a responsibility of
the grade above on the way to promotion; for a chief member at B, A, or S, which has no grade above,
what the decision owner states before the period; from C or D, coaching and an improvement period,
in one clause that replaces the paragraph on their terms and on keeping the grade after a C. The
attempt before a delegation no longer "gives no S", and the willingness and ability rule names
promotion alone, since S no longer rests on a delegation; it applies from the first period that
starts after its edition, as no period is declared any more. Promotion stops naming "a single high
score", which belonged to the work score, and its full-cycle definition follows the entry bullets
that use it. The charter's example of a rule that binds a role quoted the removed step that confirms
a tier; it now quotes a sentence that remains. An earlier `Unreleased` entry that counted five
decision-owner sentences counts the three that remain. Review 2's findings that asked for a test
(what separates D from C, which columns of the grade above count, which requirements a period called
on) are declined under D1.

**D5. The work score goes.** Use Scores with Care leaves `docs/grow.md`, and the scales become two;
the heading becomes Two Scales, One Line of Evidence. No route in `v10.3.0` reaches the old anchors
of the scales, How a Period Is Read or Evidence for a Tier (`git grep` on `v10.3.0` outside the
Changelog finds `grow.md#assess-fairly` and `grow.md#tiers-performance-at-ones-own-grade`, which
stay), so they need no pointer; the Changelog names them. The released heading in `docs/evolve.md`
keeps a pointer, now to the tiers. The page's opening, `canonical_for` and the charter's topic list
stop naming work scores. The full-cycle definition moves to Promotion, the only section that still
uses the term, without the cycle of a responsibility, which no section uses now.

**D6. The previous Change's Changelog entry stops saying that Use Scores with Care moved to this
page and gained a link**, since this Change removes it (Contributing step 5).

## Risks / Trade-offs

- [Without written means of measuring, two assessors read a tier differently] → the principles stay
  (same grade and evidence, same tier; two assessors who know the work); the means of measuring are
  left to be set outside these guidelines.
- [A team was using the work score or the procedure] → the change reaches members only at the next
  release; until then they use the released edition their project names.
- [The version] → `proposal.md` (Impact).

## Migration Plan

None beyond the Changelog. Rollback: revert the Change.
