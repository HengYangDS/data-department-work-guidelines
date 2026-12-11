## Context

See [proposal.md](proposal.md) — Why. The constraints that shape the approach:

- `.editorconfig` line 9 declares `max_line_length = 100` under `[*]`, so it applies to every
  file the repository holds.
- Change `wrap-the-wide-lines` (archive `openspec/changes/archive/2026-12-02-wrap-the-wide-lines/`)
  wrapped "the fifteen" lines it found in the repository's own text and left sixteen others: "a URL
  (12: nine reference definitions and three tool downloads with their checksums), a literal command
  (2, in \"Publish a release\"), or a description string (2)". Its design D2 keeps the two
  description strings at their width. Tables the proposal leaves outside its count — it counts "45
  lines outside fences, tables, `openspec/changes/archive/` and released Changelog sections" — and
  no rule states what their width is.
- Installed ETHOS "lets Prettier preserve the author's wrapping and keeps markdownlint's line-length
  rule off for every repository it governs", so no gate holds the width
  (`openspec/changes/archive/2026-12-02-wrap-the-wide-lines/design.md`, "Non-Goals"). Both are
  gates this repository does not own.
- `CONTRIBUTING.md` step 4 of "Make a change" is where the page already tells a contributor how to
  write: quoting originals, keeping literals, and reading the page as rendered. The width rule
  belongs in the same step, not in a page of its own.

## Goals / Non-Goals

**Goals:**

- A contributor who writes a line past 100 columns can tell from `CONTRIBUTING.md` alone whether
  the line must be wrapped.
- The sentence states what the wrapping Change already followed for a literal, and gives the one
  thing it left open — a table row's width — the owner it lacked.

**Non-Goals:** the proposal's out-of-scope boundary. Of it, a check for the width needs a word: a
gate would have to tell prose from a literal and from a table row, and the wrapping Change declined
that for the reason its design gives (installed ETHOS's formatter would accept layouts the rule
refuses). If such a check arrives, it joins here as the sentence's enforcement and adds no second
statement of the rule.

## Decisions

### D1. The rule lives in CONTRIBUTING, not in a new page

The repository's map gives Contributing the change route: `docs/README.md` lines 109–110 read
"OpenSpec and ETHOS own repository change authority and historical-source recovery and retirement;
`[Contributing](../CONTRIBUTING.md) leads to them`", and the rule binds only people who change it.
Alternative considered: a page under `docs/`; a layout rule for this repository's files is
repository governance, not a guideline for the department's work, and the topics own the latter.

### D2. The literal carve-out is stated as one kind, not as a list of files

The wrapping Change named two literal commands and two description strings it met; a list of files
would go stale, and the next long URL would have no answer. The sentence names what makes a line
exempt: its only long part is one literal — a URL, a literal command or a value.

### D3. It says "the width `.editorconfig` declares", not "100"

The value has one owner and the sentence points at it, which is what `guidance-discovery`'s "Unique
normative owner" asks of a restatement. Alternative considered: repeating `100`; a change to
`.editorconfig` would then need this sentence edited in step, a second live paragraph.

### D4. Table rows are exempt, and this Change states it

This part restates no earlier rule. `CONTRIBUTING.md` alone holds 19 rows past the width — nine at
198 columns, ten at 132 — counted in that file at `dee69fc5` with
`awk 'length($0)>100 && /^\|/'`; across the tracked Markdown, 161 outside the archive. A row's
width follows its columns and wrapping one breaks the table, so the exemption follows from the
form, not from a preference. The wrapping Change left tables outside its count and said nothing
about their width, so the question came back at the release-steps check and would come back again.
Stating it here gives the answer one owner, and `CONTRIBUTING.md` stays the page a contributor
reads. Alternative considered: leaving table rows unmentioned; the width rule would then read as
requiring a wrap that breaks every table in the repository.

### D5. The sentence sits in step 4, after the clause about quoting originals and keeping literals

That clause already tells the writer what may not change; the width clause says what must, so it
follows the material it qualifies.

## Risks / Trade-offs

- **An archived Change's reasoning, now read as a rule.** The literal carve-out becomes the
  repository's current statement of it; the archived Changes stay its history. If the two ever
  disagree, the page wins because it is the one a contributor reads, and that disagreement is a
  Change of its own. Reversible: deleting the clause returns the page to its prior text.
- **A literal that is really prose.** A contributor could call a long sentence "a value" to keep
  it unwrapped. The review of a change is where that is caught; a gate cannot tell the two apart,
  as the wrapping Change's design says.
