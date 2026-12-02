# Design

## Context

See `proposal.md` (Why). Every line number here is at `b8bb1c3c`. The classification of the
remaining restatements was taken at `dbceb14f` and kept in local, untracked evidence; the three
places were found again at `b8bb1c3c` by their text.

## Goals / Non-Goals

**Goals:** three restatements that say what the charter says are removed, and the reader is led to
the charter's rule where the topic needs it.

**Non-Goals:**

- The 42 restatements whose meaning differs from their owner in a must or should, a subject, a
  condition, a carrier or a list of items. The department head decides which copy prevails
  (`anchor-the-shared-rules-in-the-charter`, `design.md` line 13). Six of them are close to the
  owner and still differ: `docs/deliver.md` lines 48 to 51, `docs/communicate.md` lines 45 to 48
  and line 20, `docs/human-agent.md` lines 178 to 179 and 163 to 164, and `docs/evolve.md` lines 78
  to 80 (their numbers at `dbceb14f`).
- `docs/human-agent.md` lines 25 to 27, "An Agent is an executing or reasoning entity, not a source
  of organizational authorization": its object is wider than the charter's (any organizational
  authorization, not only self-granted authority), so it stays.
- No new wording for the charter.

## Decisions

### D1: Data quality and adoption, lines 104 to 105

The clause "and the duties under each bind with the force they state" says that each duty in the
list binds with the force of its own rule word. The charter's How to Read a Rule says the same for
every rule (`docs/charter.md` lines 35 to 37) and that the same words bind members and their Agents
(lines 39 to 41). The clause adds no condition, carrier or subject. The first half of the sentence,
"The questions below apply as the proposed use requires", is the topic's own scope and stays.

The sentence becomes "The questions below apply as the proposed use requires." The reader loses a
reminder that the list mixes must and should; the list's own rule words still say which is which.
It would differ if the clause meant that the duties bind even where a question does not apply, which
the sentence does not say.

### D2: Practice and evolution, lines 102 to 103

"Every task must meet the hard boundaries" links the charter's four non-negotiable boundaries,
which bind "you", every member and Agent, in all work (`docs/charter.md` lines 39 to 41 and 117 to
125). A task has no bearer narrower than "you", and the sentence adds no condition or carrier.

The sentence goes, and the paragraph opens "A member should reliably carry critical
responsibilities within their competence and authority, without depending on repeated rescue." The
reader loses nothing: the first hard-risk bullet (lines 95 to 98) links the boundaries, and the
paragraph after (lines 107 to 111) says that every task still owes them. It would differ if "every
task" were read as a duty on the work itself, not on people.

### D3: Human–AI collaboration, line 57

The Agent's limit "Must not grant itself organizational authority" has the force, subject and
object of the charter's "An Agent, tool, or repository file cannot grant organizational authority
to itself" (`docs/charter.md` lines 92 to 93), which binds like must because a rule stated as fact
in a body section does (lines 51 to 52). The charter's subject covers the Agent. The other limit,
commitments on people's behalf, is the topic's own and stays.

The cell becomes "Must not make commitments on people's behalf; for its authority, see two kinds of
authority", with the link `charter.md#two-kinds-of-authority`. The anchor is the charter's heading
at line 77 and is already linked from `docs/README.md`, `docs/evolve.md` and `docs/grow.md`. The
reader loses no rule: the self-grant limit is one link away, and lines 25 to 27 of the same topic
still say that an Agent is not a source of organizational authorization. It would differ if the
row's Agent-only subject were read as narrower than the charter's Agent, tool or file in a way that
matters; the charter's rule binds an Agent all the same.

The table's column width changes; the formatter sets it.

## Risks / Trade-offs

- [A reader of one topic no longer sees the rule there] → Each place keeps or gains a link to the
  charter's section, or the same topic links it a few lines away.
- [Each S class rests on one reading] → The design states, for each place, the reading under which
  it would differ, and the independent review checks the owner text against it.
