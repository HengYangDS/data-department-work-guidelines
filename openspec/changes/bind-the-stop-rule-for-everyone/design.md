# Design

## Context

See `proposal.md` (Why). On `54abe1ee` the stop rule stands in `docs/charter.md` lines 55 to 64: one
sentence of triggers (subject or target, authority or decision owner, critical facts, consequences),
then the boundary clause. The charter's opening routes to it with a subset of the triggers (lines 17
to 19). Restated triggers stand at `docs/decide.md` lines 24 and 43, `docs/deliver.md` lines 22 to
24, `docs/communicate.md` lines 21 to 23 and `docs/README.md` lines 72 and 73, each with a link to
the rule. `docs/human-agent.md` lines 158 to 175 hold the Agent list with no link. The interface
sentences are `docs/data.md` lines 223 to 232; the hard risks are `docs/evolve.md` lines 86 to 102.
The topics' restatements are read place by place in `build/evidence/b4b-links/map.md` sections 2.2,
2.5 and 2.7 (taken at `7a63c52c`; the lines above are re-read at `54abe1ee`).

## Goals / Non-Goals

**Goals:** one statement of when to stop, in the charter, that binds members and Agents alike; each
topic links to it and states only what it adds; no situation in which anyone stopped before is
lost.

**Non-Goals:** the delegation-time sentence at `docs/human-agent.md` lines 42 to 45 and the data
topic's own stop conditions (lines 43 and 101) stay, as the Q6d report fixed; the other
restatements of `map.md` wait for the second B4b Change.

## Decisions

**D1. The charter's triggers become one list with one action.** The existing sentence's four
triggers become the first item, word for word; the four situations follow as items, in the words of
`docs/human-agent.md` lines 163 to 172. The action stays the charter's: stop the affected action and
either ask an authorized person to decide or escalate. The boundary clause stays a separate
paragraph, since its action differs (make it visible; disclose and correct). Two parts of the last
item overlap it: hiding a failure and presenting a guess as fact cross boundary 1, "Tell the truth".
A sentence after the list says that where continuing would also cross a boundary, or one has been
breached, the boundary clause applies as well, so both actions bind and neither replaces the other.
The charter's opening names the section without listing triggers. Alternative: a second sentence
"The same applies when…". Rejected: a list keeps eight conditions readable and shows that one action
covers them.

**D2. The Agent list becomes a link, and its one uncovered item stays for Agents.** The items of the
old list map as follows:

- instructions in conflict, unrecognized or unknown work, contradicted verification or expired
  evidence, and the harms of continuing are the charter list's new items;
- a target or fact source that cannot be identified is its first item (target, critical facts);
- a responsible person who cannot be identified is boundary 3, "Name the owner", through the
  boundary clause, and `docs/human-agent.md` lines 43 to 45 and 114, which stay;
- insufficient authority, crossing a permission, compliance, security or data boundary, and an
  irreversible action without authorization are boundary 2, "Stay in bounds", through the boundary
  clause;
- an irreversible action without recovery is not a stop anywhere in the charter: the L2 minimum
  response under Form Follows Risk asks to obtain a rollback or degradation path, which is a
  precondition. This item stays in Stop and Handoff as an Agent duty, in its own words.

The Q6d report's table assumed every item but the four was already in the charter; this one was not,
so whether it binds everyone is to be put to the department head. The sentence "Independent
authorized work may continue when it does not depend on the stopped action." stays; it restates
execution and delivery, not the charter, and belongs to the second Change. Alternative: add the
recovery item to the charter list now. Rejected: it would add a duty for members that Q6d did not
decide.

**D3. A restated trigger list gives way to the stop rule.** In analysis and decisions the two
sentences of Frame the Right Problem become one, "Stop and escalate says when to stop.", since they
restated the same rule in one section. Execution and delivery and the task map take the same
sentence; it names the section and states no rule. A subset of the triggers reads as the whole list,
and four of the five places left out consequences. In communication the restatement goes and the
topic keeps its own duty: when the stop rule applies, follow it and say what makes it apply before
asking anyone to act. "Clarify or escalate" gives way to the charter's action; clarifying the
missing facts stays open, since only the affected action stops. "The gap" pointed back to missing
facts or authority, which the sentence no longer names, so it became "what makes it apply".
Alternative: keep each topic's subset as a reminder. Rejected for the reason above.

**D4. The data topic keeps the default lead arrangement only.** The charter's interface rule now
comes first, as what governs accountable ownership and the interfaces of cross-domain work, so the
should that follows cannot be read as continuing into it. The should then covers only the default of
one accountable task lead, with its "explain any different arrangement". Three phrases go: the
should on "clear professional interfaces", which contradicted the charter's must and the topic's
own; "accountability remains mandatory", which the charter's "end-to-end responsibility must not
dissolve into 'everyone'" carries; and "You must use the charter's interface contract to make each
side's needs and delivery evidence explicit.", which restated that rule. The L1 and L2 assignment,
the same-person sentence and the sentence that a shared interface does not transfer responsibility
or grant authority stay; they add to the charter rather than restate it (the same-person sentence is
the second Change's).

**D5. Six hard risks become one linked item.** The list's lead sentence keeps its force ("cannot
offset"); its first item names a breach of any of the four non-negotiable boundaries, or Agent
output taken as fact or as authority, with links to both charter sections. Mapping: fabricated or
hidden facts, uncertainty as certainty, and concealed blockers or failures are boundary 1;
completion without verification is boundary 4; action beyond authorization is boundary 2; Agent
output as fact, authorization or a substitute for responsibility is the two kinds of authority and
boundary 3. Repeated manual rescue and rhetoric or activity counts stay as items. Alternative: drop
the six with no replacement. Rejected: the list judges delivery risk, and a reviewer must still find
them.

**D6. A5 goes into Contributing step 5.** Step 5 already asks for the Changelog entry; it now asks
the Change to update every statement it makes untrue, an earlier `Unreleased` entry included. B4a
made the Changelog's "eleven requirements" (B3c's entry) untrue, and its own entry left out the
requirement it added. The count is an item of B4b's plan; the name is added with it.

## Risks / Trade-offs

- [A situation in which someone stopped is lost] → D2 maps every item of the Agent list; the one
  item without a charter stop stays for Agents.
- [A member's routine work slows] → only the affected action stops; finding out why a check failed,
  or which instruction prevails, goes on. The cost that remains: when verification contradicts
  expectation, even a failing check in a member's own L0 work, the affected action waits for an
  authorized person's decision, which in L0 work takes one exchange under Form Follows Risk. The
  Q6d report stated this assumption, and the department head chose option 2 on it.
- [A pointer sentence reads as a new rule] → in analysis and decisions, execution and delivery and
  the task map it only names the section; communication's own duty is named in `proposal.md`
  (Duties).
- [The version increment] → `proposal.md` (Impact) gives both readings; the department head decides
  at the release.

## Migration Plan

None beyond the Changelog. The anchors `charter.md#stop-and-escalate` and
`human-agent.md#stop-and-handoff` stay. Rollback: revert the Change.
