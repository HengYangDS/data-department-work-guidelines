# Proposal

## Why

Assess Fairly in grades, tiers, and growth (`docs/grow.md` at `566bc7d5`) has the decision owner
choose two assessors who know the work for every member, and lets the department head designate a
team lead as the decision owner for a team. On 2026-12-02 the department head stated how the
department assesses: it is a first-level department, without the layers that would give every member
two assessors. The department head alone assesses the lead of each vertical team and each member of
a horizontal function; within a vertical team, the department head and the team lead assess the
other members together. The statement is recorded in `build/evidence/retrospectives/2026-12-02.md`
("Who assesses, 16:33").

## What Changes

- Assess Fairly names who assesses, as above, in place of the two assessors and of a team lead
  designated as the decision owner; who may see a tier follows.
- The task map's entry for assessing, and the charter's example of a rule that binds a role, which
  quotes the replaced sentence, follow.
- The Changelog records the change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for `assessor`, `decision owner` and `team
lead`; no requirement names who assesses a tier.

## Duties

- **Altered:** who assesses a tier (`docs/grow.md#assess-fairly`); who sees a tier: the member and
  those who assess them.
- **Removed:** the decision owner choosing two assessors who know the work, neither of them the
  member; the department head designating a team lead as the decision owner for a team's tiers and
  promotions.
- **Unchanged:** the department head as the decision owner for tiers and promotions; the same tier
  for the same grade and evidence; reading against one's own grade; no quota; no one else sees a
  tier, Agents included.

## Impact

- `docs/grow.md`, `docs/README.md`, `docs/charter.md`, `CHANGELOG.md`.
- Version: a duty changes; the next release already takes a major increment for the previous Change
  (`state-each-tier-plainly`), and the department head settles the release.
- `architecture-publications` is told after landing.
