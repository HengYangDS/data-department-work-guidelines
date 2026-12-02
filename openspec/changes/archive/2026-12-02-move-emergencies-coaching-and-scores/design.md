# Design

## Context

See `proposal.md` (Why). On `2bde6040` the three sections stand in `docs/evolve.md`: Grow Capability
Through Real Work (lines 78 to 96), Use Scores with Care (lines 126 to 141, a subsection of Review
Critical Risks) and Emergencies and Exceptions (line 226 to the end). The last paragraph under
Emergencies and Exceptions ("Specific rule changes still follow Contributing. Team adoption must be
shown through real work, not inferred from publication.") answers the sentence before it: a mechanism
fix for repeated emergency exceptions still goes through the rules for changing them (the Chinese
source at `66680ce7`: 「同类紧急例外反复出现，就按机制问题处理。具体规则变更仍需走仓库治理流程」). Seven links
point to the three anchors (`git grep`, lane at `2bde6040`): six from other places (the task map
twice, the charter, the route of `docs/deliver.md`, and `docs/grow.md` twice) and the route of
`docs/evolve.md`. No topic but the charter has an "Applies to" line.

## Goals / Non-Goals

**Goals:** each section stands in the topic of its subject, with its words and force unchanged; every
route to it reaches it within one link of where the reader starts, and every route it gave still
leaves it within one link; the old anchors still lead
to it; every opening follows the order the charter describes (when to use, applies to, route,
purpose).

**Non-Goals:** no rule is reworded except where a decision below says so; Review Critical Risks and
its hard-risk list stay in `docs/evolve.md` (the department head's answer to Q6a named three
sections); replacing restatements with links, and settling copies that differ, are B4b.

## Decisions

**D1. Emergencies and Exceptions goes to the end of `docs/deliver.md`, under the same heading.** The
anchor name stays `#emergencies-and-exceptions`, so a page that cites it changes only the file.
Alternative: right after Before Acting, as the other way to start acting. Rejected: it would sit
between the routine steps, while the route paragraph of `docs/deliver.md` (now leading with it) and
the task map already send an urgent reader straight to the section.

**D2. Grow Capability Through Real Work goes after The Professional Sequence in `docs/grow.md`,
before Tiers.** The opening paragraph of the sequence sends each grade along the "capability path",
which is this section. Alternative: inside The Next Step. Rejected: the path applies at every grade,
not only to the step toward the next one.

**D3. Use Scores with Care becomes the last subsection of Three Scales, One Line of Evidence.** That
section introduces the work score and its table; the subsection says how a score is used. Its link to
tiers becomes a link within the page.

**D4. Each old heading stays with one line that points to the new place.** The publication
requirement's scenario "A section moves" asks for it, and the department head's answer to Q6a took
the pointer and a minor version. Under the charter's How to Read a Rule, a section that only points
elsewhere states no rule.

**D5. The rule-change paragraph stays in `docs/evolve.md`, at the end of Improve the Existing
Mechanism.** It completes the step from a repeated failure to a mechanism, and "still" reads after
that section's own "the admission conditions above still apply". Alternatives: the end of the file,
where it would fall under the pointer heading of D4 and lose its force; the end of Management
Responsibilities, where it would follow the guideline maintainers' "should not" and could read as
their duty. Both rejected.

**D6. The emergency section gains one sentence that links restoring shared or production data to
`data.md#change-shared-or-production-data`** (gap 2 of the Skill walkthroughs). Restoring such data is
a change that section already governs; the sentence states that duty by linking rather than copying,
as `docs/deliver.md` already does for data delivery. It says nothing about timing: whether a restore
made as containment meets the data section's requirements is that section's rule, unchanged here.
Alternative: copy the data section's list. Rejected: a restatement.

**D7. The escalation names the decision owner** (gap 3). "The person who must decide, and by when"
becomes "the decision owner and by when they must decide", linked to the charter's definition. The
charter defined the term in B4a; the meaning is unchanged. Alternative: leave it to B4b's single
report shape. Rejected: the gap lies on this Change's escalation route, and the edit is one phrase.

**D8. The openings follow the moves and one order.** The "When to use" of `docs/deliver.md` adds an
urgent failure or breach, and its route leads with the urgent route, as the task map does and the
guidance-discovery requirement asks. That of `docs/evolve.md` drops coaching and keeps its urgent
route, now linking to deliver (Contributing step 4: a route may link to any page). That of
`docs/grow.md` names coaching and scoring a piece of work, and its route names the coaching path, in
page order. `docs/evolve.md` and `docs/human-agent.md` put the route before the purpose, the order
`docs/charter.md` describes and the other topics follow. The `canonical_for` of deliver and grow and
the charter's list of topics name what each page now owns.

**D9. Two moved sections gain one link each, to keep a route they had.** Use Scores with Care stood
under Review Critical Risks, whose hard risks no fluency or effort offsets; "delivery risk" now links
there. The emergency section's "mechanism problem" stood on the page that handles mechanisms; it now
links to `evolve.md#improve-the-existing-mechanism`, where the rule-change paragraph also stands (D5).
Each attaches a link to a statement already made, as `docs/deliver.md` already does for data
delivery; neither restates a rule.

## Risks / Trade-offs

- [A sentence changes while moving] → each block moves by a script that cuts and inserts the exact
  bytes; the review compares the moved text with the base byte for byte.
- [A page elsewhere links an old anchor] → the pointers of D4 and the Changelog's list of moved
  anchors; `architecture-publications` is told after landing (`publications/ddwg/concepts.md` lines 68
  and 69). The film repositories pin `docs/evolve.md` by commit.
- [The work score's levels read differently on one page] → the three scales give "1 to 5", the moved
  subsection says to define levels; the move puts them under one heading but does not create the
  difference. It goes to B4b's list of differing copies.

## Migration Plan

None beyond the Changelog. Rollback: revert the Change; the pointers make a partial revert safe.
