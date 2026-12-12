## Context

See [proposal.md](proposal.md). The facts the decision rests on:

- The clause this Change illustrates is `CONTRIBUTING.md` lines 49–50, landed in `3e08fc3f` by
  the Change `state-the-width-carve-out`.
- Three lines of the same page run past the width with a literal as their only long part: the
  `ethos publish` command at 122 columns, `gh release create` at 107, and `glab release create` at
  119. Each is a command a reader copies. The section also holds commands within the width, which is
  why the example names one command rather than the section's commands as a group. Counted
  2026-12-12 in the lane with `awk 'length($0)>100 && $0 !~ /^\|/'`.
- The page links within itself bare: line 67 reads `[Check](#check)`, so a pointer to a section of
  this page needs no path.

## Goals / Non-Goals

**Goals:** a contributor who has read step 4 can tell, without leaving the page, whether a line
whose long part sits inside backticks is the kind the clause keeps.

**Non-Goals:** an example of every kind, a second rule, and any change to the wording that landed.

## Decisions

### D1. One instance, beside the statement

The clause gives the reader a test ("its only long part is one literal") and no sample. A sample
shows the test applied to a line that is unmistakably the kind: a whole command inside backticks,
nothing else on the line. The sentence therefore names one release command the page already carries,
rather than a form the reader has to imagine.

### D2. A pointer to the page's own lines, not a copied string

Copying a command into the rule would put the same text in two places: a change to the command
would leave the example stating something the page no longer does. Pointing at the section keeps one
source, and the pointer cannot disagree with what it names. Alternative considered: an invented
sample such as `--flag=verylongvalue`; it would be the only string in the page that is not real.

### D3. The reason travels with the instance

The clause says which lines stay wide but not why, and the why is what lets a reader judge a case
the one command does not cover. Splitting a command would break what a reader copies, so the
sentence says that. It adds no rule: the effect of a split is already how the clause's other half
reads, where quoted originals and literals are kept unaltered (earlier in step 4).

## Risks / Trade-offs

- **The pointer goes stale.** If the `ethos publish` command leaves that section, the pointer names
  a place that no longer holds it. The review of that change is where it is caught; it is one
  sentence in the page that would be edited then.
- **The instance is weaker than the criterion.** One command does not cover a long URL or a long
  value. The clause names those kinds itself, and the example is there to show the test applied,
  not to enumerate.
