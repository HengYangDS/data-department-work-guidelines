# Proposal

## Why

Three sections sit in a topic whose subject they do not share. Practice and evolution
(`docs/evolve.md`) holds the response to an emergency, which is a stage of delivery; the coaching
path, which is how a member grows; and the use of work scores, which is how one piece of work is
judged. On 2026-12-02 the department head chose to layer the topics by one basis, with emergencies
moving to execution and delivery and coaching and the work score moving to grades, tiers, and growth:
the question named the three sections (`build/evidence/b3c-specifications/q6a-zh.md` line 32), and the
answer 「1 三层」 is recorded at 09:30 in `build/evidence/retrospectives/2026-12-02.md`. The approved
plan's item B4c carries the move (same file, section at 12:09).

The walkthroughs of the department work Skill found two gaps on the same routes: the emergency route
does not lead to restoring shared data, and the escalation does not identify the person who must
decide (`build/evidence/add-the-department-work-skill/checks.md` line 30). B4a also handed this item
the work of making every opening follow one order
(`openspec/changes/archive/2026-12-02-anchor-the-shared-rules-in-the-charter/design.md`, Non-Goals).

## What Changes

- **Emergencies and Exceptions** moves from `docs/evolve.md` to the end of `docs/deliver.md`. Its
  words stay, apart from one added sentence and one added link: the sentence links restoring shared
  or production data to `data.md#change-shared-or-production-data`, and "mechanism problem" links to
  `evolve.md#improve-the-existing-mechanism`.
- **Grow Capability Through Real Work** (the coaching path) moves from `docs/evolve.md` to
  `docs/grow.md`, after the professional sequence that links to it.
- **Use Scores with Care** moves from `docs/evolve.md` to `docs/grow.md`, as a subsection of the three
  scales that define the work score. Its tier link becomes local, and "delivery risk" links to
  `evolve.md#review-critical-risks`, the section it stood under.
- Each old heading in `docs/evolve.md` stays with one line that points to the new place. The
  paragraph on rule changes and team adoption, which closed the emergency section, stays in
  `docs/evolve.md` at the end of Improve the Existing Mechanism.
- The openings follow the moves and one order (when to use, route, purpose): deliver names an urgent
  failure or breach and puts its urgent route first; evolve drops coaching from "When to use"; grow
  names coaching and scoring a piece of work and routes to the coaching path; evolve and human-agent
  put their route before their purpose. The `canonical_for` fields of deliver and grow, and the
  charter's list of topics, name what each page now owns. Every link to a moved section points to its
  new anchor.
- The escalation in `docs/communicate.md` names the decision owner (`docs/charter.md#roles-and-records`)
  where it said "the person who must decide".
- The Changelog lists the three moved anchors.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for `emergenc`, `urgent`, `coach`,
`score`, `evolve`, `decision owner`, `restore`, `restoring` and `section moves`. The hits are the
task-route requirement of `guidance-discovery` (lines 66 and 67: a reader can identify the decision owner, and "the urgent route
SHALL come before routine routes"), its scenario at lines 93 to 98, the "decision owner" of its line
175, and the publication scenario "A section moves". The task map keeps the urgent route first, the
escalation names the decision owner more exactly, and this Change follows the scenario; no
requirement is contradicted or narrowed.

## Duties

No duty is added, removed or altered. The moved sentences keep their words and their reach: no topic
but the charter has an "Applies to" line. The paragraph on rule changes stays in a body section, so it
keeps its force under the charter's reading of what binds. The added sentence on restoring shared or
production data states a duty of `data.md#change-shared-or-production-data` by linking to it. The two
links of design D9 attach to statements already made, and the sections they reach bind as before.
"The decision owner" names the person the escalation already required, as the charter defines it.
The opening edits state no rule.

## Impact

- `docs/evolve.md`, `docs/deliver.md`, `docs/grow.md`, `docs/human-agent.md`, `docs/README.md`,
  `docs/charter.md`, `docs/communicate.md`, `CHANGELOG.md`.
- A minor version. The requirement "Versions follow the compatibility of the public surface" makes
  compatible additions and deprecations minor (`openspec/specs/publication/spec.md`): the pointers
  deprecate the old anchors and the openings add routes; its scenario "A section moves" rules out a
  major increment; and the department head's answer to Q6a took a minor version for the pointers.
- `architecture-publications` maps coaching and emergencies to `docs/evolve.md`
  (`publications/ddwg/concepts.md` lines 68 and 69, read 2026-12-02) and is told of the new anchors;
  the two film repositories pin `docs/evolve.md` by commit and are unaffected.
- Out of scope, for B4b's list of differing copies: the three scales give the work score "1 to 5"
  while Use Scores with Care says to define its levels if scoring is used; and Use Scores with Care
  restates what the three scales say a score and a tier judge. Review Critical Risks and its hard-risk
  list stay in `docs/evolve.md`; replacing restatements with links is B4b.
