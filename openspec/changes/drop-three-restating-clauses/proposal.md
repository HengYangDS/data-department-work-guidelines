# Proposal

## Why

Three sentences in the topics repeat a rule that the charter already states, with the same force,
subject, object and conditions. A reader who meets the copy reads the rule twice, and a later change
to the charter would leave the copy behind. The plan anchored in
`anchor-the-shared-rules-in-the-charter` removes a restatement and links its owner once the copy
says the same thing; a copy whose meaning differs waits for the department head to decide which
copy prevails (that Change's `design.md`, line 13). Of the 63 restatements classified at
`dbceb14f`, two say the same thing, as does one place on Agent authority counted apart; 42
restatements, six of them close, and `docs/human-agent.md` lines 25 to 27 differ and are left.
Every line number is at `b8bb1c3c`.

- Data quality and adoption (`docs/data.md`), Move from a Signal to Controlled Use (lines 104
  to 105): "the duties under each bind with the force they state". The charter's How to Read a Rule
  gives each rule word its force and says that the same words bind members and their Agents
  (`docs/charter.md` lines 35 to 41).
- Practice and evolution (`docs/evolve.md`), Review Critical Risks (lines 102 to 103): "Every
  task must meet the hard boundaries", whose link text points at the charter's four non-negotiable
  boundaries. Those bind "you", every member and Agent, in all work (`docs/charter.md` lines 39 to
  41 and 117 to 125).
- Human–AI collaboration (`docs/human-agent.md`), the role table (line 57): the Agent's
  "Must not grant itself organizational authority". The charter says that an Agent, tool or
  repository file cannot grant organizational authority to itself (`docs/charter.md` lines 92 to
  93), a rule stated as fact in a body section that binds like must (lines 51 to 52).

## What Changes

- **Data quality and adoption:** the sentence ends after "as the proposed use requires".
- **Practice and evolution:** the sentence "Every task must meet the hard boundaries." goes; the
  paragraph opens with the sentence on carrying critical responsibilities.
- **Human–AI collaboration:** the Agent's limit reads "Must not make commitments on people's
  behalf; for its authority, see two kinds of authority", with the link to the charter's section.
- **Changelog:** one `Changed` entry.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for "restate", "restatement", "one owner",
"owner", "hard boundary", "hard boundaries" and "link"; the requirement that bears on this is
"Unique normative owner" (`openspec/specs/guidance-discovery/spec.md`): each general obligation has
one editable owner, and its consumers are updated by link. This Change makes three places follow it.
No requirement is contradicted or narrowed.

## Duties

- **Unchanged:** no duty or permission is added, removed, widened or narrowed. Each removed clause
  repeats a charter rule that already binds the same people with the same force; the Agent's other
  limit, commitments on people's behalf, stays in the table.

## Impact

- `docs/data.md`, `docs/evolve.md`, `docs/human-agent.md`, `CHANGELOG.md`.
- Version: removing a restatement with no change of duty is compatible; the next release is major
  because of `state-each-tier-plainly`, so this Change does not set the increment.
