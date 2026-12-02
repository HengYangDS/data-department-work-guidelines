# Proposal

## Why

Four places say "you", or state their own condition, where the guidelines mean a narrower person or
one shared condition. The department head decided all four on 2026-12-02, after
`name-who-approves-a-practice` set them aside (its design's Non-Goals). Every line number is at
`b867b7ab`.

- Execution and delivery, Emergencies and Exceptions (`docs/deliver.md` lines 155 to 156): "Once
  risk is controlled, you must verify the correction on affected data and dependent uses, complete
  the record, and review the cause." Under the charter "you" binds every member, so the discoverer
  of step 1 must also complete the record and review the cause, although step 2 gives the response
  and follow-through to the person responsible for the affected work (lines 142 to 143). Step 1's
  "the responsible data or production owner" (line 141) does not say whether that is step 2's
  person.
- Practice and evolution, Admit Practices and Prevent Recurrence (`docs/evolve.md` lines 24 to 25):
  "Before admitting a rule, ... as department practice, you must establish" need and cost, trial and
  evidence, ownership and exit. "You" binds every member, not only the one who proposes the
  practice.
- The same section (`docs/evolve.md` lines 45 to 46): "You should retire a rule that has lost its
  subject, ...". The same topic's review rhythm already gives keeping, revising or retiring
  practices to the department head or an appointed guideline maintainer (lines 142 to 150).
- Four copies of whether roles may be held by one person state different conditions: the charter's
  Roles and Records says "when policy permits" (`docs/charter.md` lines 197 to 198); human–AI
  collaboration says "A task lead may also decide or accept when authorized" (`docs/human-agent.md`
  line 64) and states no condition for the roles of delegated work (line 89); and data quality and
  adoption says "where authority and risk permit" (`docs/data.md` lines 228 to 229). The decision
  named three copies; line 64 holds the charter's own three roles, so it is the same decision.

## What Changes

- **Execution and delivery:** the follow-through sentence names the person responsible for the
  affected work. Step 1 says that the responsible data or production owner is the domain or
  production owner of the affected data, under data quality and adoption, which can differ from
  the person in step 2.
- **Practice and evolution:** the first sentence of the admission paragraph binds whoever proposes a
  practice. The retire sentence names the department head or an appointed guideline maintainer, and
  says that anyone may propose a retirement.
- **Charter, Roles and Records:** the same-person sentence reads "when policy, authority, and risk
  permit".
- **Human–AI collaboration and data quality and adoption:** their three same-person sentences keep
  their roles and take the charter's conditions by a link instead of stating their own.
- **Changelog:** one `Changed` entry.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "same person", "retire", "proposer",
"propose", "emergency", "follow-through", "binds" and "whom". The only requirement on whom a rule
binds is "A reader can tell what binds and whom" (`openspec/specs/guidance-discovery/spec.md`),
which asks the charter to say how a rule names whom it binds; this Change makes four places follow
that reading. "retire" and "propose" in `openspec/specs/publication/spec.md` are about contributor
commands and Changes. No requirement is contradicted or narrowed.

## Duties

- **Narrowed, in execution and delivery:** verifying the correction on affected data and dependent
  uses, completing the record and reviewing the cause after an emergency move from "you" to the
  person responsible for the affected work. A discoverer who is not that person no longer must do
  them.
- **Unchanged, in the same section:** whom the discoverer notifies. Step 1 now says who the
  responsible data or production owner is; it adds no one to notify.
- **Narrowed, in practice and evolution:** establishing need and cost, trial and evidence, and
  ownership and exit before admission moves from "you" to whoever proposes the practice.
- **Altered, in the same section:** retiring a rule moves from "you" (should) to the department head
  or an appointed guideline maintainer (should). **Added:** anyone may propose a retirement.
- **Narrowed, in four places:** a task lead, decision owner and acceptor may be the same person
  only when policy, authority and risk permit (before, in the charter, policy alone). In human–AI
  collaboration, a task lead may also decide or accept under the same conditions (before, when
  authorized), and the roles of delegated work gain them (before, none). The assignments of data
  quality and adoption gain policy (before, authority and risk).

## Impact

- `docs/deliver.md`, `docs/evolve.md`, `docs/charter.md`, `docs/human-agent.md` (two places),
  `docs/data.md`, `CHANGELOG.md`.
- Version: the next release is major because of `state-each-tier-plainly`, so this Change does not
  set the increment. It narrows and alters duties, which the Changelog records.
