---
subject: data-department-work-guidelines:decision:rewrite-conditions-in-the-records
role: decision
state: canonical
decision_id: DR-0014
decision_status: accepted
date: 2026-12-28
relations:
  current_owner: ../../openspec/specs/publication/spec.md
  updates: DR-0006
---

# DR-0014: The Rewrite's Conditions Live in the Decision Records

## Context

DR-0006 allows one rewrite of published history as a recorded exception. The publication
requirement "Published history changes only by the recorded decision" carries the promise that
published history changes only as a decision records, and the amendment of DR-0008, DR-0010,
DR-0012 and DR-0013 wrote the rewrite's one-time conditions into its scenarios. At `d35f9e5a` the
requirement held nine scenarios and 113 lines: six of them restated what the records allow about
original metadata, trees, message lines, private peer identities, quoted ids, recreated tags and
citations. The rewrite has run: Change `remove-generated-line-from-history` applied it at
`8ebe79c3`.

On 2026-12-28 an architecture review and a repository audit found the requirement holding the
same conditions as the records, and the repository owner chose the most complete route to
separate them. OpenSpec validation refuses a MODIFIED requirement that omits a scenario the
main specification still has, so the requirement cannot be shortened in place; only a REMOVED
requirement and an ADDED requirement replace one.

## Decision

The requirement "Published history changes only by the recorded decision" is replaced by
"Published history changes only by a recorded exception". The new requirement states the same
promise, the two Forges' signed commit graph and the protections, and names DR-0006 and the
records that amend it as the only source of the exception's conditions. Three of its scenarios
stay: a governed integration reaching both peers, a change that goes beyond the recorded
exception, and another rewrite proposed. The six one-time mechanics scenarios and "The rewrite
would change more than the line" leave the requirement; DR-0006, DR-0008, DR-0010, DR-0012 and
DR-0013 keep their content, and what they allow changes nothing.

## Alternatives Rejected

- Keeping the mechanics in the requirement kept each condition in two places, so every amendment
  edited both a record and the requirement.
- Shortening the requirement in place under its old name is refused by OpenSpec validation, which
  requires a MODIFIED requirement to keep every scenario of the main specification.
- Keeping the old name and hollowing out the six scenarios to point at the records would keep
  their names, which still describe the mechanics, and would leave no falsifiable condition.

## Consequences and Boundary

Current references name the new requirement: the scenario "A tag is recreated in the decided
rewrite" of "An edition is released on a Forge by that Forge's own evidence", the release guide
and `SECURITY.md`. The old name stays in release history entries and in the records written
before this one, as the record of their time. No duty, gate or rule in force changes, and no
commit of the rewrite is touched.

## Evidence and Revisit

The repository owner asked on 2026-12-28 to apply the review's recommendations in full and chose
the most complete route. The counts come from `openspec/specs/publication/spec.md` at `d35f9e5a`,
and the validation refusal from the installed OpenSpec release. Revisit if another rewrite is
proposed, which needs its own decision record and Change, or if the conditions are moved again.
