# Proposal

## Why

`apply-four-owner-decisions` left two questions for the department head, who answered both on
2026-12-02. The first review of this Change raised a third, on retiring admitted templates, tools
and Agent workflows, which he answered on 2026-12-03. Keeping and combining an admitted practice,
and a retire sentence in practice and evolution that names every admitted practice, were found by
the later reviews and put to him on 2026-12-03 as a fourth question. This Change carries the three
decisions and one reading he has not confirmed: "an admitted department practice" includes a
platform mechanism, which practice admission admits (`docs/evolve.md` lines 24 to 25) but none of
the three decided questions named; the fourth question asks him to check it. Every line number is at
`1cc62bd8`.

- Execution and delivery, Emergencies and Exceptions (`docs/deliver.md` lines 140 to 147): the
  discoverer notifies the responsible data or production owner, who can differ from the person
  responsible for the affected work; that person alone must now verify the correction, complete the
  record and review the cause (lines 157 to 159), and no sentence says that anyone tells them.
- The charter's keep-or-retire sentence (`docs/charter.md` lines 178 to 180): "You should keep" and
  "You should combine or retire it", for a concept, role, process, tool, or document. Under it every
  member should retire a department rule, template, tool or Agent workflow, while practice and
  evolution gives retiring a rule to the department head or an appointed guideline maintainer
  (`docs/evolve.md` lines 45 to 47), and its quarterly review gives them keeping, revising or
  retiring rules, templates, tools and Agent workflows (line 151). On the reading above, the Change
  also reaches a platform mechanism.

## What Changes

- **Execution and delivery:** step 1 says that whoever discovers it also notifies the person
  responsible for the affected work. It also says "who can differ" of the data or production owner,
  so that the difference is tied to the owner and not the data, and the new sentence repeats its
  subject so that it cannot be read as the owner.
- **Charter:** after the keep-or-retire sentence, a sentence says that retiring an admitted
  department practice follows practice and evolution, with a link to that topic. It names no kinds
  of practice: practice and evolution says what it admits.
- **Changelog:** one `Changed` entry, and one word in the entry of `apply-four-owner-decisions`
  ("which can differ" to "who can differ"), whose "which" could attach to the data: the ambiguity
  the first review found in step 1.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "notify", "discover", "emergency",
"retire" and "rule". "notify" matches nothing; "discover" matches only the name of
`guidance-discovery`; "emergency" matches a scenario that routes an emergency to its section first
(`openspec/specs/guidance-discovery/spec.md` lines 93 to 98), which this Change leaves as it is;
"retire" in `openspec/specs/publication/spec.md` is about contributor commands. "rule" matches
several requirements of `guidance-discovery`; those that bear on this Change are "Unique normative
owner", whose scenario "A Change alters a duty" this Change follows (the duties are edited in their
owning sections, named under Duties and recorded in the Changelog, and the charter points to the
owning topic rather than restating it), and "A reader can tell what binds and whom". None is
contradicted or narrowed.

## Duties

- **Added, in execution and delivery:** whoever discovers an emergency must also notify the person
  responsible for the affected work (step 1 states the discoverer's actions as fact, which binds
  like must).
- **Narrowed, in the charter:** members no longer should retire an admitted department practice
  under the keep-or-retire sentence (a platform mechanism included, on the reading above). Keeping
  it is unchanged; so is combining it, except that retiring what a combination replaces now follows
  practice and evolution. Retiring every other concept, role, process, tool, or document is
  unchanged.
- **Added, in the charter:** retiring an admitted department practice (a platform mechanism
  included, on the reading above) happens only through practice and evolution. The new sentence is
  stated as fact with its own subject; it does not continue the should before it, so it binds like
  must (charter, How to Read a Rule).

## Impact

- `docs/deliver.md`, `docs/charter.md`, `CHANGELOG.md`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not
  set the increment. It adds and narrows duties, which the Changelog records.
