# Design

## Context

See `proposal.md` — Why. The review used the `blader--humanizer` patterns, the `riekelt--technical-writing`
style rules and the `obra--writing-clearly-and-concisely` rules; its table of findings is
`build/evidence/diagnosis-20261230/committee-writing.md`. The governing rules are the charter's
reading of rules and the publication requirement's version scenario.

## Goals / Non-Goals

**Goals:**

- Every reviewed sentence states its point without the flagged pattern, with the same meaning.
- The four renamed headings keep a working route in the current tree.

## Non-Goals**

- Rewriting the 信达雅 definition, decision-record bodies, or the frozen pointer stubs.

## Decisions

### 1. Rewrite the sentence, not the point

Each rewrite replaces the pattern with a direct statement, keeping the facts, qualifications,
owners and links of the original. A sentence whose only role was emphasis after a list is cut.

### 2. Rename headings and update every in-tree link

The publication scenario after `move-policy-topics-to-governance` says a moved section leaves no
pointer page and its incoming links change in the same edit. The same rule applies to a renamed
heading: every link site, the Changelog included, points at the new anchor, and the Changelog entry
names the moved anchors. An earlier release tag keeps its own anchors.

### 3. Leave decision records as historical records

The two em-dash pairs in DR-0003 and DR-0005 are punctuation-only, but accepted records are
amended rather than rewritten; the review's own rule says so. They stay, and the evidence records
why.

### 4. Skip the weak requirement-name change

"Reader interpretation is reviewed without staged adoption theater" keeps its name; requirement
names are cited by name across archived Changes and the Changelog, and the wording is a weak item.
A later spec Change may rename it with its citations.

## Risks / Trade-offs

- A rewritten sentence could lose a qualification → each rewrite keeps the list, condition and
  owner of the original, and the markdown-links and prose gates run on the result.
- An external link to a renamed anchor breaks in the current tree → release tags keep their own
  anchors, and the Changelog names the new ones.
