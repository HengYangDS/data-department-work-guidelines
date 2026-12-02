# Proposal

## Why

The stop rule has one owner, the charter's Stop and Escalate, yet on `54abe1ee` other places restate
part of its triggers, and the fullest list binds only Agents. Human–AI collaboration's Stop and
Handoff (`docs/human-agent.md` lines 158 to 175) makes an Agent stop on four situations that the
stop rule does not name: instructions in material conflict; another person's unrecognized or
uncommitted work, or work of unknown ownership; verification that contradicts expectation, or
expired evidence; and continuing that would hide a failure, pollute a source of truth, enlarge harm,
or require presenting a guess as fact. Hiding a failure and presenting a guess as fact already cross
the charter's boundary on truth, whose own action applies. A member reading the Agent list can infer
that they need not stop in the rest. Five places restate two or three of the triggers: analysis and
decisions twice in Frame the Right Problem (`docs/decide.md` lines 24 and 43), execution and
delivery (`docs/deliver.md` lines 22 to 24), communication (`docs/communicate.md` lines 21 to 23)
and the task map (`docs/README.md` lines 72 and 73); the charter's own opening routes with a subset
(`docs/charter.md` lines 17 to 19). Execution and delivery, communication and the task map leave out
consequences. The topics' restatements are mapped in `build/evidence/b4b-links/map.md` section 2.2;
the task map and the charter's opening were read at `54abe1ee`.

On 2026-12-02 the department head chose that the four situations bind everyone and move into the
charter (question Q6d, `build/evidence/retrospectives/2026-12-02-report-zh.md`; the answer is
recorded in the decisions table of `build/evidence/retrospectives/2026-12-02.md`). The same question
fixed the parts that do not depend on the choice: the restated triggers become links; the data
topic's interface sentence follows the charter's must and keeps only the default lead arrangement;
and six of the eight hard risks in practice and evolution, which restate the four non-negotiable
boundaries and the two kinds of authority, link to the charter. This Change carries that scope and
the plan's item A5; the rest of B4b follows in a second Change.

## What Changes

- **Charter, Stop and Escalate:** the trigger sentence becomes a list, and the four situations join
  it with the same action: stop the affected action and either ask an authorized person to decide or
  escalate. A sentence after the list says that where continuing would also cross a boundary, or one
  has been breached, the boundary clause applies as well. The charter's opening names the section
  without listing triggers.
- **Human–AI collaboration, Stop and Handoff:** the Agent list gives way to a link to the stop rule.
  The one item the charter does not carry, an irreversible action that lacks recovery, stays as an
  Agent duty; the sentence on independent work stays.
- **Analysis and decisions, execution and delivery, the task map:** each restated trigger list gives
  way to "Stop and escalate says when to stop."
- **Communication:** the restated triggers give way to the stop rule; the topic keeps its own duty,
  now worded "say what makes it apply before asking anyone to act".
- **Data quality and adoption:** the charter's interface rule governs accountable ownership and the
  professional interfaces of cross-domain work; by default such work has one accountable task lead.
  The should on clear interfaces, "accountability remains mandatory" and the must that restated the
  interface contract go.
- **Practice and evolution, Review Critical Risks:** six hard risks become one item that links the
  four non-negotiable boundaries and the two kinds of authority; repeated manual rescue and rhetoric
  or activity counts stay.
- **Contributing, step 5:** a Change updates every statement it makes untrue, an earlier
  `Unreleased` Changelog entry included (A5).
- **Changelog:** the count of specification requirements becomes twelve, and B4a's entry names the
  requirement it added. B4a made the count untrue, and its entry left out the requirement it added;
  the count is an item of B4b's plan and the name is added with it. A5 adds the rule that would have
  caught the count. The added duty for members is
  recorded under Added and the rest under Changed.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. `openspec/specs` was searched for `stop`, `interface`, `hard risk`,
`unknown ownership` and `conflict`. The hits are guidance-discovery's requirement "A reader can tell
what binds and whom", which asks the charter to give the stop rule a section and anchor (it keeps
both), its scenario "A project cites a shared rule" (the anchor `charter.md#stop-and-escalate` is
unchanged), and the scenario at line 81, in which an Agent can state the missing facts and stop
conditions (the conditions now stand in the charter, one link from the task map). No requirement is
contradicted or narrowed.

## Duties

- **Added for members:** stop the affected action and either ask an authorized person to decide or
  escalate when instructions materially conflict; when another person's unrecognized or uncommitted
  work, or work of unknown ownership, appears; when verification contradicts expectation or evidence
  has expired; and when continuing would pollute a source of truth or enlarge harm. For hiding a
  failure and presenting a guess as fact, the boundary clause already made members stop, make it
  visible and escalate, and it still does. Owner: `docs/charter.md#stop-and-escalate`.
- **Altered for Agents:** the statement leaves `docs/human-agent.md#stop-and-handoff` for
  `docs/charter.md#stop-and-escalate`. On the situations the charter's list carries, an Agent that
  had to stop and escalate now stops and either asks an authorized person to decide or escalates;
  where continuing would also cross a boundary, or one has been breached, the boundary clause's
  action applies as well. An irreversible action that lacks recovery, which the charter does not
  name, keeps the Agent's duty to stop and escalate in `docs/human-agent.md#stop-and-handoff`.
  Whether it should bind everyone is an open question for the department head.
- **Altered in communication:** "clarify or escalate" gives way to the charter's action, ask an
  authorized person to decide or escalate; clarifying the missing facts stays open, since only the
  affected action, asking someone to act, stops, and it waits for the authorized person's decision.
  The topic's own duty applied when decisive facts or authority were missing ("state the gap"); it
  now applies whenever the stop rule applies ("say what makes it apply"). Owner:
  `docs/communicate.md#know-what-the-exchange-must-accomplish`.
- **Removed without change in force:** the data topic held a should ("clear professional
  interfaces") and a must ("You must use the charter's interface contract …") on the same duty, and
  the charter holds the must. The contradicting should and the restating must go; the charter's must
  binds as before. "Accountability remains mandatory" goes; the charter's "end-to-end responsibility
  must not dissolve into 'everyone'" carries it. Owner: `docs/charter.md#form-follows-risk`.
- No other duty is added, removed or altered. The hard risks that become a link are review criteria;
  the boundaries they restated bind as before. The sentences in analysis and decisions, execution
  and delivery and the task map that name the stop rule state no rule of their own; each topic's own
  conditions, such as the data topic's permission and quality triggers, stay.

## Impact

- `docs/charter.md`, `docs/human-agent.md`, `docs/decide.md`, `docs/deliver.md`,
  `docs/communicate.md`, `docs/README.md`, `docs/data.md`, `docs/evolve.md`, `CONTRIBUTING.md`,
  `CHANGELOG.md`.
- Version, under the publication requirement "Versions follow the compatibility of the public
  surface", which makes incompatible changes to normative duties major and compatible additions
  minor. This Change's author judges it minor: in most of the added situations a member already had
  to stop or refrain under an existing rule (unclear authority, facts or consequences; the boundary
  on truth; human–AI collaboration's rule not to close, overwrite or clean up work of unknown
  ownership), and no route or anchor is removed. The major reading: where a member could previously
  go on, they must now stop, a stricter duty for anyone who relied on the old text. The department
  head decides the increment of the next release with its other open SemVer questions.
- Out of scope, for the second B4b Change: the Agent's delegation-time stop sentence
  (`docs/human-agent.md` lines 42 to 45), the other restatements of shared rules in
  `build/evidence/b4b-links/map.md` sections 2.1 to 2.12, "Blocked" and the rosters, the report
  shape, the R and U sentences, and the work score's levels.
