# Proposal

## Why

`bind-the-stop-rule-for-everyone` moved the Agent-only stop list of human–AI collaboration into the
charter, except one item the charter does not carry as a stop: an irreversible action that lacks
recovery. The charter's L2 row requires a rollback or degradation path for such an action, which
reads as a precondition rather than a stop, so the item stayed in Stop and Handoff as an Agent duty
(that Change's design D2,
`openspec/changes/archive/2026-12-02-bind-the-stop-rule-for-everyone/design.md`). On 2026-12-02 the
department head chose that it binds everyone too (question Q13; the answer and its confirmation are
recorded in the section "Decisions recorded, 14:43" of
`build/evidence/retrospectives/2026-12-02.md`).

## What Changes

- **Charter, Stop and Escalate:** the list gains "it is irreversible and lacks a recovery path",
  with the same action as the other items: stop the affected action and either ask an authorized
  person to decide or escalate.
- **Human–AI collaboration, Stop and Handoff:** the Agent-only sentence goes; the link to the stop
  rule and the sentence on independent work stay.
- **Changelog:** the `Unreleased` entries of `bind-the-stop-rule-for-everyone` say that the charter
  does not name this situation and that it stays an Agent duty; both are now untrue and are updated
  (Contributing step 5).

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for `stop`, `irreversib` and `recovery`.
The hits are three places in `guidance-discovery`: the requirement "A reader can tell what binds and
whom" (line 160), which asks for the stop rule's section and anchor; its scenario "A project cites a
shared rule" (line 174), which links the anchor; and the scenario at line 81, in which an Agent can
state the missing facts and stop conditions. The section and anchor stay. No requirement is
contradicted or narrowed.

## Duties

- **Added for members:** stop the affected action and either ask an authorized person to decide or
  escalate when the affected action is irreversible and lacks a recovery path. Owner:
  `docs/charter.md#stop-and-escalate`.
- **Altered for Agents:** the statement leaves `docs/human-agent.md#stop-and-handoff` for
  `docs/charter.md#stop-and-escalate`; an Agent that had to stop and escalate now stops and either
  asks an authorized person to decide or escalates, as for the other items of the list. The Q13
  question had said the Agent's duty would not change; on 2026-12-02 the department head accepted
  this change for every item of the list, so that one list and one action bind everyone (question
  Q14, recorded in the section "Decisions recorded, 14:54" of the same retrospective).
- No other duty is added, removed or altered. The L2 minimum response is unchanged.

## Impact

- `docs/charter.md`, `docs/human-agent.md`, `CHANGELOG.md`.
- Version: the same reading as `bind-the-stop-rule-for-everyone` (its proposal, Impact). This
  Change's author judges it minor, since an irreversible action is L2 work, which already requires a
  rollback or degradation path; the major reading is that a member who went on without
  one must now stop. The department head decides the increment at the next release.
