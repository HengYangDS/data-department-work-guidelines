---
subject: data-department-work-guidelines:decision:remove-agent-co-author-lines
role: decision
state: canonical
decision_id: DR-0012
decision_status: accepted
date: 2026-12-23
relations:
  current_owner: ../../openspec/specs/publication/spec.md
  updates: DR-0010
---

# DR-0012: The Rewrite Also Removes Agent Co-Author Lines

## Context

DR-0006 records the repository owner's decision of 2026-12-01 that the commit history carries no
agent traces, agent co-authors among them. No commit on `dev` had a co-author line then. On
2026-12-23 an agent session published eight commits to both Forges on `dev`, each ending with a
co-author line that names Claude Opus 5. They are eight of the nine commits from `40b29d9e` to
`fe30769d`; once the rewrite has run, these ids name counterparts without the line. No release tag
contains one of them.

The rewrite that DR-0006 records and DR-0010 widens has not run. All eight commits descend from
`69ce0d05`, where the commits it replaces start, so it gives them new ids in any case. The
requirement did not let it remove a co-author line.

## Decision

The rewrite also removes any co-author line that names an agent, together with the blank line above
it. As with the line "Generated with Claude Code", no blank line stays where a removed line stood.
The requirement
[Published history changes only by the recorded decision](../../openspec/specs/publication/spec.md)
is amended to say so. Everything else that DR-0006, DR-0008 and DR-0010 say stands.

## Alternatives Rejected

- Keeping the eight lines would leave the history short of the decision of 2026-12-01. Removing them
  later would take a second rewrite and another recorded exception, and would again replace every
  commit from the first of the eight on.
- Rewriting the eight commits now, ahead of the pending rewrite, would break clones of `dev` twice,
  and no recorded exception covers it.
- Letting the removed lines leave blank lines would match what ETHOS 0.2.0's rebuild does today: it
  keeps every byte that its record does not declare, so 73 messages would end with two blank lines
  and eight with one. The rewrite would not have to wait for ETHOS, but it would leave a trace of
  what it removed.

## Consequences and Boundary

The rewrite replaces the same commits and recreates the same tags as before. ETHOS runs it; until
then the lines stay in the published history. It cannot meet the requirement until ETHOS's rebuild
removes the blank line with the line, which ETHOS has been asked to do. The rebuild record declares
the line by a keyed digest and a count. Another agent line found before the rewrite runs changes
that count or adds an entry, and needs no new decision record. By the decision of 2026-12-01, new
commits name no agent as author, committer or co-author and carry no line such as "Generated with
Claude Code".

## Evidence and Revisit

The repository owner made both choices on 2026-12-23: to remove the eight lines rather than keep
them, and to let no blank line stay. The requirement names the kind of line, as the decision of
2026-12-01 does. Git's trailer parser, run on that day over every local branch, tag and
`refs/keep/` ref, finds these eight co-author lines and no other. The counts of blank lines come
from ETHOS 0.2.0's own rebuild function, run that day over the 81 messages. Revisit if the rewrite
is abandoned or replaced.
