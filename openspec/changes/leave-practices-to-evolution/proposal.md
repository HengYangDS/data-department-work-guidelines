# Proposal

## Why

`notify-and-retire-as-decided` left a fourth question for the department head, who answered it on
2026-12-03 by choosing option 1: keeping and combining an admitted department practice go to
practice and evolution with retiring it, and practice and evolution's retire sentence covers every
admitted practice, a platform mechanism included. Every line number is at `8c28b840`.

- The charter (`docs/charter.md` lines 178 to 182): "You should keep" and "You should combine or
  retire it" bind every member and Agent, and the sentence after them leaves only retiring an
  admitted department practice to practice and evolution. Practice and evolution's quarterly review
  gives keeping, revising or retiring rules, templates, tools and Agent workflows to the department
  head or an appointed guideline maintainer (`docs/evolve.md` line 151).
- Practice and evolution's retire sentence (`docs/evolve.md` lines 45 to 47) names only a rule,
  although the same section admits "a rule, template, tool, Agent workflow, or platform mechanism"
  (lines 24 to 25); no sentence names who retires a platform mechanism.
- The task map's entry "Improve a practice" (`docs/README.md` lines 82 to 85) says that the
  department head or an appointed guideline maintainer "retires a rule that costs more than it
  returns".

## What Changes

- **Charter:** "Retiring an admitted department practice follows practice and evolution" becomes
  "Keeping, combining, or retiring an admitted department practice follows practice and evolution".
- **Practice and evolution:** the retire sentence says "a practice" instead of "a rule".
- **Task map:** the entry "Improve a practice" says "retires a practice" instead of "retires a
  rule".
- **Changelog:** no new entry. The `Unreleased` entries that this Change would make untrue or leave
  short are updated, as step 5 of "Make a change" in `CONTRIBUTING.md` asks: the entry of
  `notify-and-retire-as-decided` states the charter sentence as it now reads; the entry of
  `apply-four-owner-decisions` states the retire sentence as it now reads, with its conditions; and
  the task map entry of `answer-the-declined-findings` says that the route also retires a practice
  that costs more than it returns.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "retire", "combine", "combining",
"keep", "admitted", "platform mechanism", "task map" and "Improve a practice". "retire" matches only
a scenario of `publication` about contributor commands; "keep" matches wording about commits and
procedures, not practices; "combine", "combining", "admitted", "platform mechanism" and "Improve a
practice" match nothing; "task map" matches requirements of `guidance-discovery` about how readers
reach the task map, which this Change leaves as they are. Its requirement "Unique normative owner"
and scenario "A Change alters a duty" are followed: each duty is edited in its owning section, named
under Duties and recorded in the Changelog, and the charter points to the owning topic rather than
restating it.

## Duties

- **Narrowed, in the charter:** members and their Agents no longer should keep or combine an
  admitted department practice under the keep-or-retire sentences. For every concept, role, process,
  tool, or document that is not admitted as department practice, those sentences are unchanged.
- **Widened, in the charter:** keeping and combining an admitted department practice, as well as
  retiring it, happen only through practice and evolution. The sentence keeps its fact form and its
  own subject, so it binds like must (charter, How to Read a Rule).
- **Widened, in practice and evolution:** the department head or an appointed guideline maintainer
  should retire any admitted practice (a template, tool, Agent workflow or platform mechanism as
  well as a rule) that has lost its subject, has no user, duplicates a source of truth, or costs
  more than it returns; anyone may propose its retirement. Before, the sentence named only a rule.
- The task map's entry states no rule: it is a list of links (charter, How to Read a Rule), and its
  wording follows the section it links.

## Impact

- `docs/charter.md`, `docs/evolve.md`, `docs/README.md`, `CHANGELOG.md`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not
  set the increment. It narrows and widens duties, which the Changelog records.
