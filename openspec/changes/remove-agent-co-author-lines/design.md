# Design

## Context

See [proposal.md](proposal.md). Read on 2026-12-23 at `93a1900b`:

- Git's own reading of trailers over all local branches, tags and kept refs finds eight co-author
  lines, all on `dev` and all naming Claude Opus 5. ETHOS's census of the same history also counts
  eight trailers. No release tag contains one of the commits.
- All eight commits descend from `69ce0d05`, where the commits that the rewrite replaces start
  (DR-0010). The rewrite gives them new ids whether or not it removes the line.
- The rebuild record that ETHOS 0.2.0 reads has a list for trailers, `trailers`, beside the list
  that declares the line "Generated with Claude Code". Each entry is a keyed digest, a count and a
  witness.
- ETHOS's rebuild writes a message without its declared lines and leaves every other byte. Run over
  the real messages, the installed function (`transformed` in `rebuild/discovery.py`) leaves one
  blank line where each of the eight co-author lines stood, and two where each of the 73 lines
  "Generated with Claude Code" stood.

## Goals / Non-Goals

**Goals:**

- The requirement allows the removal of agent co-author lines, and nothing beyond it.
- A contributor learns from Make a change that such a line does not belong in a commit.

**Non-Goals:**

- No rewrite runs here, and the rebuild record does not change here.

## Decisions

### D1. The pending rewrite removes the lines

A second rewrite later would need another recorded exception and would again replace every commit
from the first of the eight on. A separate rewrite now would break clones of `dev` twice. Joining
the pending one replaces no further commit.

### D2. The requirement names the kind of line, the rebuild record declares each one

The requirement speaks of a co-author line that names an agent, as the owner's decision does. The
rebuild record declares the line by its digest and count. Another agent line found before the
rewrite runs changes that count or adds an entry, without a new decision.

Readiness judges only declared lines and would not report an undeclared one. The Change that
prepares the record therefore compares the declared counts with the census's count for local
branches.

### D3. DR-0012 updates DR-0010 only

DR-0010 replaced DR-0006's sentence on how far the decision reaches, and the form allows a sentence
one mark. DR-0012 therefore adds to DR-0010: to the sentence that lists the replacements and to the
one that says what a new commit keeps.

### D4. No blank line stays, so ETHOS changes and not the requirement

The requirement has always asked for the blank line above "Generated with Claude Code" to go, while
ETHOS's specification keeps every undeclared byte (`repository-governance`, scenario "Declared
message items leave the message"). The rebuild record cannot settle this, since an entry declares
its line alone. Relaxing the requirement to two blank lines was put to the owner, who declined it
on 2026-12-23. ETHOS is therefore asked to remove the line, its line break and the blank line above
it.

### D5. The rule stands in Make a change

ETHOS counts co-author lines in its census but refuses no commit for one. The rule therefore joins
the step that says what a commit message states, and it covers author, committer, co-author and the
generated line.

## Risks / Trade-offs

- [ETHOS's rebuild leaves blank lines today, and its rewrite is not released yet] → the rewrite
  cannot be published before ETHOS removes them; the requirement states what the result must meet,
  and the lines stay in the history until then.
- [Clones and pins made of the eight commits break when the rewrite runs] → they would break without
  this Change too, and the commit map covers them.

## Migration Plan

Until the rewrite runs, a later record can withdraw this choice. After it runs, the lines are gone
from the accepted history.
