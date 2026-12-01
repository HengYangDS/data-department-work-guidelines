# Proposal

## Why

The eight topics declared as normative sources in `.ethos/profile.toml` state the department's
duties. The specifications state many of them a second time: `openspec/specs/work-practice/spec.md`
(885 lines, 19 requirements, 144 SHALL or SHALL NOT clauses, counted at `fb0db667` with `grep`)
restates the topics, and the guidance-discovery requirement "Task routes preserve the work-quality
contract" carries 34 scenarios, most of them duties of members and Agents. Both texts stand at the
same level of authority with no rule for which one prevails, and they have parted: the
specification makes the review cadence a binding default (`work-practice/spec.md:592-593`), while
`docs/evolve.md:168-169` says the owner should use those defaults. On 2026-12-01 the department head
decided that the topics are the only normative text and the specifications state only checkable
promises; DR-0007 records it.

## What Changes

- DR-0007 records the decision: a work duty of members and Agents is stated only in its topic; a
  specification states what the repository promises its readers, the projects that cite it, and
  its maintainers, and cites a topic where it needs a duty.
- The `work-practice` capability is retired: all 19 requirements are removed.
- In `guidance-discovery`, the requirements "Task routes preserve the work-quality contract" and
  "New verified facts govern current work" are removed. Three of the removed scenarios state reader
  routes, not duties, and join "Task-oriented guidance discovery", with a scenario that keeps the
  removed requirement's promise of start, stop and verification cues. "Unique normative owner"
  names the topic section as the owner of a work duty and specifications among the texts that cite
  it and do not restate it; the work-practice scenario on owning the writing definition moves
  there. "Reading guidance is independent of tool installation" states its first sentence as a
  promise of the repository.
- `openspec/config.yaml` carries the decision to authors: a proposal names each duty it adds,
  alters or removes; a specification cites the topic that owns a duty instead of restating it.
- `openspec/specs/README.md`, the maintainers' index of capabilities, drops its row for the
  work-practice specification; the task map stays the route for members and Agents.
- The design maps every obligation of the removed text to the topic that states it, and lists
  where the removed text said more (D3) and the rules a topic states without must, should or may
  (D4).
- The charter's Form Follows Risk section says that, outside examples, a rule stated as fact
  binds like must, unless it continues a should or may. This is the department head's disposition
  of design D4.

No other topic under `docs/` changes in this Change unless the department head decides to bring a
difference in design D3 into its topic.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `work-practice`: retired; every requirement is removed.
- `guidance-discovery`: "Task-oriented guidance discovery", "Unique normative owner" and "Reading
  guidance is independent of tool installation" are modified; "Task routes preserve the
  work-quality contract" and "New verified facts govern current work" are removed.

## Impact

- `openspec/specs/work-practice/` is deleted at archive; `openspec/specs/guidance-discovery/spec.md`,
  `openspec/specs/README.md`, `openspec/config.yaml`, `docs/charter.md`, `docs/decisions/` (DR-0007
  and the register), `CHANGELOG.md`.
- No member or Agent route or contributor command changes. The charter's new sentence changes how
  a rule stated as fact is read: it binds like must. For the rules the removed text stated at SHALL
  that is no change; a rule stated as fact that no specification stated now binds more firmly,
  which is a change of duty. The department head left every difference in design D3 as its topic
  states it. This Change judges the next edition's increment minor: no duty is removed and no route
  or command changes, and the charter's reading rule is an addition that the published
  specification already applied to the rules it stated.
- Nothing runs the removed scenarios: the repository has no tests (`CONTRIBUTING.md:37-38`).
- Out of scope: the specifications that restate ETHOS or configuration mechanisms (`quality`,
  `verification`, and parts of `publication` and `repository-governance`), the reader-route repair,
  and skills, each for a later Change.
