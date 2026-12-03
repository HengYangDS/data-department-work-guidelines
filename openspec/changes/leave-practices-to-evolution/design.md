# Design

## Context

See `proposal.md` (Why). Every line number here is at `8c28b840`. The fourth question was put to the
department head on 2026-12-03, with option 1 (both places change) recommended and option 2 (no
change) carried in `notify-and-retire-as-decided` as the default; he chose option 1 the same day.
Option 1's comparison named the department head or an appointed guideline maintainer as who retires
a platform mechanism, so the reading put to him with the question, that "an admitted department
practice" includes a platform mechanism, is part of what he chose.

## Goals / Non-Goals

**Goals:** the charter no longer asks every member and Agent to keep, combine or retire an admitted
department practice, and sends all three to practice and evolution; practice and evolution names who
retires every kind of practice it admits.

**Non-Goals:**

- The quarterly review (`docs/evolve.md` line 151) does not list platform mechanisms; one is
  reviewed, revised and maintained as its admission set (lines 33 to 38), and retiring one now has a
  named owner. The fourth question left line 151 out of both options; the gap is recorded for a
  later question to the department head.
- Combining has no sentence of its own in practice and evolution: it works through admitting the
  combined practice (`docs/evolve.md` lines 36 to 38) and retiring what it replaces (lines 45 to
  47), and for rules, templates, tools and Agent workflows also through the quarterly review's
  "revise". This Change adds no wording for it.
- The keep-or-retire sentences for what is not admitted as department practice: a team's own tools,
  documents and processes stay with whoever keeps them.
- A Changelog entry of its own: the earlier `Unreleased` entries are updated instead, so that each
  states the change from 10.3.0 as it now stands.

## Decisions

### D1: The charter leaves keeping, combining and retiring to practice and evolution

The sentence after the keep-or-retire sentences becomes "Keeping, combining, or retiring an admitted
department practice follows practice and evolution", with the link `evolve.md` unchanged. It keeps
the three verbs of the sentences before it, so that none of them is left to every member and Agent
for an admitted practice. It still names no kinds of practice: practice and evolution says what it
admits (`docs/evolve.md` lines 24 to 25). It stays in fact form with its own subject and does not
continue the should before it, so it binds like must.

### D2: Practice and evolution retires a practice, not only a rule

The retire sentence (`docs/evolve.md` lines 45 to 47) says "a practice" instead of "a rule". In that
section a practice is one proposed or admitted as department practice, and only an admitted one can
be retired, so the sentence reaches templates, tools, Agent workflows and platform mechanisms as
well as rules, and the department head or an appointed guideline maintainer retires each of them.
Its four conditions apply to every kind as they do to rules, and anyone may still propose a
retirement. The duty stays should.

### D3: The task map follows the section it links

The entry "Improve a practice" (`docs/README.md` line 85) says "retires a practice that costs more
than it returns", so that the route describes the section it links. It states no rule.

## Risks / Trade-offs

- [Members and their Agents may no longer keep or combine an admitted practice on their own] → The
  department head's decision; anyone may propose its retirement, and for rules, templates, tools and
  Agent workflows the quarterly review decides keeping and revising.
- [The department head or an appointed guideline maintainer gains a should-duty between quarterly
  reviews for every admitted practice] → The cost stated with option 1, which he chose.
- [The quarterly review does not list platform mechanisms] → A Non-Goal; one is reviewed, revised
  and maintained as its admission set, the retire sentence now names who retires one, and the
  quarterly review's gap goes to the department head as a later question.
