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

- DR-0007 records the decision: a duty of members and Agents is stated only in its topic; a
  specification states what the repository promises its readers, the projects that cite it, and
  its maintainers, and cites a topic where it needs a duty.
- The `work-practice` capability is retired: all 19 requirements are removed.
- In `guidance-discovery`, the requirements "Task routes preserve the work-quality contract" and
  "New verified facts govern current work" are removed. Three of the removed scenarios state reader
  routes, not duties, and join "Task-oriented guidance discovery". "Unique normative owner" names
  the topic section as the owner of a duty and specifications among the texts that cite it.
- `openspec/config.yaml` carries the decision to authors: a proposal names each duty it adds,
  alters or removes; a specification cites the topic that owns a duty instead of restating it.
- `openspec/specs/README.md` drops its route from "Apply it to actual work" to the work-practice
  specification; the task map is the reader's route.
- The design maps every obligation of the removed text to the page that states it and lists where
  the two differ.

No topic under `docs/` changes in this Change unless the department head decides to bring a
difference into a topic; the design lists the differences.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `work-practice`: retired; every requirement is removed.
- `guidance-discovery`: "Task-oriented guidance discovery" and "Unique normative owner" are
  modified; "Task routes preserve the work-quality contract" and "New verified facts govern current
  work" are removed.

## Impact

- `openspec/specs/work-practice/` is deleted at archive; `openspec/specs/guidance-discovery/spec.md`,
  `openspec/specs/README.md`, `openspec/config.yaml`, `docs/decisions/` (DR-0007 and the register),
  `CHANGELOG.md`.
- No duty, member or Agent route, or contributor command changes, so the public surface that
  `publication` defines for SemVer is unchanged. A later Change that changes a duty edits its topic
  and names the duty in its proposal.
- Nothing runs the removed scenarios: the repository has no tests (`CONTRIBUTING.md:37-38`).
- Out of scope: the specifications that restate ETHOS or configuration mechanisms (`quality`,
  `verification`, and parts of `publication` and `repository-governance`), the reader-route repair,
  and skills, which are later steps of the committee's roadmap.
