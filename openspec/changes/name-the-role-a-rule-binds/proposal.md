# Proposal

## Why

The charter's How to Read a Rule says that a rule saying "you" binds every member and the Agents
acting under their delegation, and that a rule that binds only a role names that role as its
subject; the department head decided this reading on 2026-12-02 (the `Unreleased` Changelog entry on
how the topics are read). Six sentences in three topics still say "you" for a duty that only one
role can carry: setting a tier or a grade from too little, setting a quota, assigning and arranging
responsibility for work, and making a method a department rule. Read as written, they bind members
who cannot carry them. The B4b map (`build/evidence/b4b-links/map.md`, Part 1, taken at `7a63c52c`)
classed two of them as binding one role and three as unclear, and the sixth, on arranging
cross-domain work, as binding everyone; the review proposed naming its role.

## What Changes

- **Grades, tiers, and growth:** the sentence on one piece of work names those who assess a tier,
  and the department head for a grade; the quota sentence names the department head.
- **Data quality and adoption:** the decision owner assigns responsibility for the actual work and
  the listed responsibilities, and explains an arrangement of cross-domain work other than the
  default; distinguishing the output, the activities and who decides and accepts stays a duty of
  everyone.
- **Charter, Form Follows Risk:** a method must pass the practice-admission test before it becomes a
  department rule; the sentence no longer says who applies the test.
- **Changelog:** one `Changed` entry.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. The requirement "A reader can tell what binds and whom"
(`openspec/specs/guidance-discovery/spec.md`) asks the charter to say how a rule names whom it
binds; this Change makes three topics follow that reading. No requirement is contradicted or
narrowed.

## Duties

- **Altered:** seven duties, in six sentences, move from "you" to the role that can carry them, with
  their force and object unchanged: those who assess a tier must not set it from one piece of work;
  the department head must not set a grade from one period, or a quota or forced distribution; the
  decision owner must assign responsibility for the actual work and the listed responsibilities, and
  should explain an arrangement other than one accountable task lead; and the duty to use the
  practice-admission test before a method becomes a department rule is stated of the method. No
  member or Agent outside those roles could carry these duties before.
- No duty is added or removed.

## Impact

- `docs/charter.md`, `docs/grow.md`, `docs/data.md`, `CHANGELOG.md`. - Version: under the
  publication requirement "Versions follow the compatibility of the public surface", a compatible
  fix, which on its own would be a patch: no duty is added or removed. The next release is major
  because of `state-each-tier-plainly`.
