# Proposal

## Why

The admission paragraph of practice and evolution (`docs/evolve.md` lines 24 to 37) says "you" for
admitting department practice, and no text says who decides it. The charter's How to Read a Rule says
that a rule saying "you" binds every member and the Agents acting under their delegation, so as
written every member must require a bounded trial, a responsible owner and evidence of net benefit
before a practice is admitted, while the guidelines name no one who admits it. The department head
decided on 2026-12-02 that the department head, or a guideline maintainer the department head
appoints, approves a rule, template, tool, Agent workflow or platform mechanism becoming department
practice. The same topic already gives these two the regular review of practices (`docs/evolve.md`
line 142 and the Quarterly row of its table), and the charter lets the department head appoint
maintainers (`docs/charter.md` lines 228 to 229).

`name-the-role-a-rule-binds` set the admission paragraph aside for this Change, and
`say-the-existing-work-record` set aside the follow-through of an emergency: "you" must verify the
correction, complete the record and review the cause (`docs/deliver.md` lines 155 to 156), although
step 2 of the same section gives the follow-through to the person responsible for the affected work
(lines 142 to 143). This Change leaves that sentence: naming the person responsible would release a
discoverer who is not that person from completing the record and reviewing the cause, and the
department head has not decided that. Every line number is at `dbceb14f`.

## What Changes

- **Practice and evolution, Admit Practices and Prevent Recurrence:** the sentence after the three
  bullets names who decides: the department head or an appointed guideline maintainer decides
  whether to admit a practice and must require a bounded trial, a responsible owner and evidence of
  net benefit. The sentence before the bullets, on what must be established, the bullets, and the
  sentence on retiring a rule stay as they are.
- **Changelog:** one `Changed` entry.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "practice-admission", "admit", "approve", "approval"
and "binds"; the only requirement on whom a rule binds is "A reader can tell what binds and whom"
(`openspec/specs/guidance-discovery/spec.md`), which asks the charter to say how a rule names whom it
binds. This Change makes one sentence follow that reading. No requirement is contradicted or
narrowed.

## Duties

- **Altered, in practice and evolution (Admit Practices and Prevent Recurrence):** the duty to require
  a bounded trial, a responsible owner and evidence of net benefit moves from "you" to the department
  head or an appointed guideline maintainer, with its force and object unchanged. A member who is
  neither no longer must require them.
- **Added, in the same section:** the department head or an appointed guideline maintainer decides
  whether to admit a practice. Before, no text said who decides. The charter lets the department head
  appoint maintainers to organize calibration and revisions; the department head decided on
  2026-12-02 to give them the admission of practices as well. No one else admits a practice.
- **Unchanged:** the duty to establish need and cost, the trial and ownership before a practice is
  admitted stays "you", which under the charter binds every member; whether it should name the
  proposer is the department head's to decide, and naming one would alter a duty. The sentence on
  retiring a rule and the follow-through of an emergency in `docs/deliver.md` stay "you" as well.

## Impact

- `docs/evolve.md`, `CHANGELOG.md`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not
  set the increment. It names who decides and takes the duty to require a trial from members who
  are not the approver, which the Changelog records.
