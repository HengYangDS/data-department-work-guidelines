# Design

## Context

The proposal gives the two failures and the two statements. Both failures were edits of Contributing
itself, not of a Change artifact, and in both the rule was rewritten where it stood rather than
moved, so neither statement applied.

## Goals / Non-Goals

**Goals:** one statement of the rule, where every edit meets it, covering a rule rewritten in place.

**Non-Goals:** a check for it. Whether a rewritten sentence kept each of its parts is a reading of
meaning; the independent review stays the means that finds a miss. The lines wider than 100 columns
outside the paragraphs edited here.

## Decisions

### D1. Step 4 of "Make a change" owns the rule

Step 4 ("Edit") governs every edit, a guidance page, Contributing and a Change artifact alike,
already says how a topic states a rule that another page holds, and already sends the reader to
communication, whose "keep actors, conditions, responsibilities, and limits intact"
(`docs/communicate.md` at `d7798b53`, line 118) is the general duty this rule applies. Step 4 links
to it and adds only what a move or rewrite needs: start from the source sentence, change only what
the new place requires, and name in the proposal anything else that changes. Step 5 is about the
Changelog and the commit, so its clause moves to step 4.

Alternatives: keeping both statements and widening both, which keeps two owners whose words have
already drifted apart; keeping only the `openspec/config.yaml` statement, which reaches the
instructions for artifacts but not the edits of guidance pages and Contributing, where both failures
happened.

### D2. The OpenSpec configuration points to the Edit step

`openspec instructions` gives every artifact the shared context, which is why
`make-contributing-the-maintainer-entry` put the clause there. A sentence that points to the Edit
step and names what it covers keeps that reach without a second statement of the rule. It names the
step, not its number, since the steps carry no anchors and a new step would renumber them.

### D3. The wording

"When a rule is moved, rewritten in place, or restated where that is allowed, as when a spec delta
restates a requirement it modifies, or in the Changelog, the new text starts from the source
sentence and keeps each of that sentence's actors, conditions, responsibilities, and limits, as
communication asks; it changes only what its new place requires or what its Change's proposal
names." It keeps the configuration's "changes only what its new place requires", adds the rewrite in
place, and lets a Change drop a part only where its proposal names it, which closes the omission
both reviews found: a part dropped without saying so. "Restated where that is allowed" keeps the
sentence before it, that a topic states another page's rule only by linking to it.

### D4. Line width

`.editorconfig` declares `max_line_length = 100`; the paragraphs this change edits (step 4 of
Contributing and the corrected `Unreleased` entry) are wrapped again at that width. The other wide
lines are a separate change, because whether a check should hold the width, and whether released
Changelog sections are wrapped again, are questions of their own: installed ETHOS 0.2.0-beta.12 runs
Prettier with `--no-editorconfig --prose-wrap preserve` (`adapters/gates/formatting.py`, lines 195
to 197) and ships a markdownlint policy that sets `default: false` without MD013
(`resources/.config/checks/markdownlint-cli2/.markdownlint-cli2.yaml`), and this repository adds no
markdownlint policy of its own, so no gate holds the width today.

## Risks / Trade-offs

- An agent that writes an artifact from `openspec instructions` without reading Contributing sees
  only the pointer. `AGENTS.md` tells every agent that changes this repository to read Contributing,
  so the pointer reaches what the agent has already been told to read.
