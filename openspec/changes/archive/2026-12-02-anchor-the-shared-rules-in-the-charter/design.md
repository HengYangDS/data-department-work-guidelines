# Design

## Context

Line numbers are those of `7d64e5fb`. The department head's decisions of 2026-12-02 set the terms:

- the topics form three layers: the charter; decide, deliver and communicate; data, human-agent, grow
  and evolve;
- a rule that binds only a role names that role as its subject;
- only a topic's body sections bind.

The approved plan's item B4a gives the charter a section and anchor for each shared rule. B4b removes
restatements and settles differing copies, after the department head decides which copy prevails.

## Goals / Non-Goals

**Goals:**

- Give the stop rule, the reading of rules, and the shared roles and records one charter section each.
- Leave no rule in any topic's opening, so that the position rule removes no duty.
- Route, rather than state, duties in `README.md` and the task map.

**Non-Goals:**

- Removing restatements in the topics, merging stop triggers, correcting the "you" that means a role,
  unifying the names of the decision owner and the work record, and defining "Blocked" (B4b).
- Moving emergencies, coaching and the work score, and making the openings follow one order (B4c).
- Naming ETHOS's writing standard as the definition's source (D8).

## Decisions

### D1. The charter's new shape

Opening, binding nothing: When to use (from lines 15-16), Applies to (line 11), a route paragraph that
also carries line 19's pointer to execution and delivery, and the purpose (lines 21-29 and the second
sentence of 31-33). Body sections in reading order:

1. How to Read a Rule (new; D2).
2. Stop and Escalate (new; D3).
3. Two Kinds of Authority (unchanged).
4. Four Non-Negotiable Boundaries (lines 94-96 move to Stop and Escalate; a link replaces them).
5. Work from Evidence (new): the first sentence of lines 31-33, lines 34-35 unchanged, lines 37-41, and
   lines 160-161, which would otherwise stand in a list of links.
6. Form Follows Risk: lines 104-109 move to How to Read a Rule; "Risk determines the form, not whether
   the underlying duty exists" stays with the risk levels.
7. Roles and Records (new; D4): lines 166-168 move here.
8. From Principle to Action: names the three layers and lists the topics by layer, with grades,
   tiers, and growth added. The writing duty of lines 152-154 moves, unchanged, into the body of
   communication's Write for Fidelity, Clarity, and Elegance, after the quoted definition; the
   definition itself stays word for word, and the new sentence gives it no reading.
9. Guideline Stewardship: lines 165-166 and 170-173.
10. Purpose: one line pointing to the opening and to Stop and Escalate (D7).

From Principle to Action is a list of links and states no rule, so How to Read a Rule names a list of
links among the parts that bind no one.

### D2. How to Read a Rule

It joins three statements that the reader needs before any rule:

- The rule words, lines 104-107, unchanged, and "you": a rule that says "you" binds every member and the
  Agents acting under their delegation; a rule that binds only a role names that role as its subject.
  Line 104's "unless a rule names a narrower subject" is the same rule, so the rule words are not
  changed.
- Which parts bind: only body sections. A topic opens with when to use it, whom it applies to where that
  is narrower than the charter, and a route to the sections where its work starts, stops and is
  verified, and it may state its purpose. That opening, a block headed **Terms**, an example labelled
  as such with all of its paragraphs and lists, a list of links and a section that only points
  elsewhere state no rule. "Outside examples" at line 107 covered every example; the new text keeps
  that for labelled examples, which in the topics are `data.md`'s two worked cases, each a section of
  its own under an "Illustrative case" label, the labelled blockquotes, and the paragraph that opens
  "For example" in `decide.md:72-77`. This brings in the topic-opening
  statements that `reduce-the-specifications` removed from `guidance-discovery` for a later Change
  (its design, D2, first row).
- Lines 107-109, limited to body sections: in a body section, a rule stated as fact binds like must
  unless it continues a should or may.

### D3. Stop and Escalate

It holds lines 16-19 and lines 94-96. "Members and their Agents must stop" becomes "you must stop",
which by D2 binds the same people. Lines 94-96 followed "Within these boundaries", so "a boundary" and
"a breach" meant the four non-negotiable boundaries; the new text names them with a link. "An authorized person" stays: when the decision owner
is the unclear fact, the decision owner cannot be the one asked.

The five links to the stop rule (`decide.md:16, 44`, `deliver.md:17`, `communicate.md:16`,
`docs/README.md:72`) and the link to the breach rule (`grow.md:217`) point to `#stop-and-escalate`. The
boundaries section keeps a link in its place: `When a boundary would be crossed or has been breached,
[stop and escalate](#stop-and-escalate).` The other stop triggers in the topics stay for B4b.

Independent review and the cross-domain interface rule stay in Form Follows Risk, where `data.md`
cites them; B4b decides whether they get sections of their own.

### D4. Two terms defined

**Decision owner**, the term the topics use 24 times: the person whose authority, in the order under Two
Kinds of Authority, covers the decision at hand, which line 49 calls "the authorized owner for the
current matter". The definition says that "authorized owner" and "authorized decision owner" mean the
same person. It does not equate "responsible person" with the decision owner: `evolve.md:210-211` uses it
for whoever is closest to the facts.

**Work record**: the record the team already keeps for the work, such as its ticket, review, project
document or product record (`deliver.md:28`, `data.md:227`). "The existing system of responsibility"
(`deliver.md:72`) is where a test, monitor or recovery path is left, not a record, and keeps its
wording. `grow.md:52`'s plural "work records" meant the evidence of a member's work and now says
"the records of the member's work".

Line 167's "authorized decision owner" becomes "decision owner", which this definition makes the same
person. Both definitions give meaning only. The role table stays in `human-agent.md`, and Roles and Records
links to it.

### D5. Topic openings

| Opening sentence (at `7d64e5fb`) | Disposition |
| --- | --- |
| `decide.md:14-17` | Moves to the start of Frame the Right Problem; link to `#stop-and-escalate` |
| `deliver.md:14-17` and the chain at 22-23 | Move to the start of Before Acting, followed by the lead-in "These questions make the commitment visible:", which ties the list to the moved must and adds no duty; link to `#stop-and-escalate` |
| `deliver.md:25-28` (the shared work record) | Moves to the end of Before Acting, after the change record it extends |
| `deliver.md:28-30` (urgent containment) | Stays as a route: "For urgent containment, go to …" |
| `communicate.md:14-18` | Moves to the start of Know What the Exchange Must Accomplish; link to `#stop-and-escalate` |
| `data.md:14-18` | Moves to the start of Answer Six Questions First |
| `data.md:20-22` | Moves to the start of Move from a Signal to Controlled Use |
| `data.md:24-30` (route table) | Stays; its cells name the sections without "must", "preserve" or "require" |
| `human-agent.md:14-15` (first sentence) | Stays: purpose |
| `human-agent.md:24-25` ("Agents follow the execution boundaries") | Stays as a route: "What an Agent checks before acting is in …" |
| `human-agent.md:15-17` ("People retain …", "An Agent is …") | Move to the start of Delegate a Boundary |
| `human-agent.md:17-18` (the Agent stops) | Leaves: `human-agent.md:43-45` states the same five triggers and adds "and ask" |
| `human-agent.md:18-19` (a person checks before accepting) | Leaves: `human-agent.md:66-68` (review and acceptance examine the facts and evidence) and step 4 at `:82` state it |
| `grow.md:15` "Grades and tiers exist to help each member grow" | Stays: purpose |
| `grow.md:15-16` "what they ask is declared before each period starts" | Leaves: Assess Fairly, step 1 (`:264-266`) states it |
| `grow.md:16-18` (use of a tier) | Moves to the start of Tiers: Performance at One's Own Grade, its subject "the decision owner" (D9) |
| `grow.md:20-27` | Stays: purpose |
| `grow.md:29-37` | Moves to the start of Three Scales, One Line of Evidence |
| `grow.md` (no route) | Gains a route paragraph to its sections, as every other topic opening has one; the new requirement asks for it |
| `evolve.md:14-15` (the aim of learning) | Stays: purpose |
| `evolve.md:15-18` (practice admission) | The list "a rule, template, tool, Agent workflow, or platform mechanism" joins the first sentence of Admit Practices, whose need item states the rest |
| `evolve.md:18-19` (bounded trial, owner, evidence of net benefit) | Moves, unchanged, to follow the list in Admit Practices: the trial item asks only how a practice could be tried |

A sentence that leaves is one that a body section of the same topic states whole. A sentence that
moves is moved unchanged, except for the subjects that D9 names. Restatements this creates within a section are B4b's to remove.

### D6. Entry files

Every rule word in `README.md:12-13` and `docs/README.md:70-72, 77-78, 83-84` goes:

- README links the definition of fidelity, clarity and elegance.
- The task map routes to Before Acting, Stop and Escalate, human–AI collaboration, and practice
  admission. The last of these states "link rather than copy" at `evolve.md:73`.

`AGENTS.md` states no rule at `7d64e5fb`.

### D7. A moved section keeps its old anchor

`#purpose` keeps a heading with one line that points to the opening and to Stop and Escalate, so that
links outside the repository still resolve. The department head chose this form on 2026-12-02 for
moved sections. The publication requirement on versions gains the scenario: the old heading stays with
a pointer, the Changelog lists the moved anchor, and the move alone takes no major increment; this
Change as a whole is minor (proposal, Duties). No other anchor moves here.

### D8. Specifications

`guidance-discovery` adds "A reader can tell what binds and whom" as a promise to readers. It covers:

- one section and anchor in the charter for the stop rule, the reading of rules, and the shared roles
  and records, which this Change anchors; the shared rules that stay in Form Follows Risk wait for
  B4b (D3);
- that the charter says how a rule names whom it binds;
- the opening and the other parts that bind no one.

The promise that every rule binding only a role names it waits for B4b, which reads every "you"
sentence: this Change corrects the five it found (D9), and more may remain.

It states the reading rule, not a work duty, so "Unique normative owner" is kept.

The scenario that the communication topic quotes the definition word for word is not changed. The
department head chose ETHOS's writing standard as the source, but ETHOS's copy still lacks "who does
the work and". DDWG would then quote a source that differs from its own text. The source is named
once an ETHOS release carries the corrected copy.

### D9. Five sentences name their role

How to Read a Rule makes "you" bind every member, so a sentence that says "you" for a duty only one
role can carry would bind people who cannot carry it. These five do so at `7d64e5fb`; each now names
the role, which is the only change to it:

- `grow.md:16-18`, the use of a tier: the decision owner. Only the member, the assessors and the
  decision owner see a tier, and the decision owner carries it into reward, promotion and selection
  (`grow.md:289-290`).
- `grow.md:264-266`, step 1 of Assess Fairly, and `grow.md:294-295`, publishing the agreement rate:
  the decision owner, whom the section names for tiers (`grow.md:260-262`).
- `grow.md:131-134`, delegating a responsibility of the next grade: the authorized owner, whom the
  same paragraph names as the one who judges and records the delegation.
- `evolve.md:208-209`, repairing the management system: managers, the subject of Management
  Responsibilities, where the sentence stands.

Other "you" sentences are not searched here. B4b reads each of the 242 sentences in the eight topics
where "you" is followed by must, should or may (case-insensitive, at `7d64e5fb`); among them
`grow.md:336` (interview scores) and `evolve.md:128` (score levels) are likely candidates.

## Risks / Trade-offs

- [A sentence judged to be purpose was a rule] → D5 lists every opening sentence with its
  disposition, and the independent review checks each against its target.
- [A link outside the repository targets an anchor that moved] → Only `#purpose` moves and it keeps a
  pointer; `#from-principle-to-action`, `#form-follows-risk` and the other anchors stay.
- [Restatements grow before B4b] → Moved sentences sit beside the text they repeat, which makes
  B4b's work visible; nothing is lost in the meantime.

## Migration Plan

The implementation, tasks and archive commits land on `dev` together through ETHOS. A revert of the
landed commits restores the former charter and openings.
