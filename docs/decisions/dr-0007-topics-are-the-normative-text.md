---
subject: data-department-work-guidelines:DR-0007-topics-are-the-normative-text
role: decision
state: canonical
decision_id: DR-0007
decision_status: accepted
decision_date: 2026-12-01
relations:
  canonical_for: where a work duty is stated, and what a specification may state
---

# DR-0007: The Topics Are the Normative Text (Accepted)

## Context

The eight topics declared as normative sources state the department's duties, and the charter
defines what must, should and may mean in them. The specifications under `openspec/specs/` stated
many of the same duties a second time: the work-practice specification restated the topics
requirement by requirement, and one guidance-discovery requirement held 34 scenarios, most of them
duties of members and Agents. The two texts stood at the same level of authority with no rule for
which one prevails, and they had already parted: the specification made the review cadence a
binding default, while its topic says the owner should use those defaults. Each change to a duty
had to be written in both, and the specification's own requirement of one editable owner for each
obligation was broken by the specification itself. The rules for writing a requirement ask for a
SHALL or MUST obligation and discourage should, so a duty the topic sets as a default was mostly
written there as binding. Nothing runs the scenarios; the repository has no tests.

## Decision

The topics are the only normative text for a work duty, a duty of members and Agents in the
department's work. A specification states only what the repository promises its readers, the
projects that cite it, and its maintainers, and what can be checked about the repository itself:
its routes, the ownership of each duty, publication and governance. The department head chose this
over keeping both texts with a rule for which one prevails.

## Alternatives Rejected

- Keeping both texts would leave every duty change written twice and the parting unresolved.
- Keeping both texts with a rule that the topic prevails would settle a conflict, but every duty
  change would still be written twice, and a reader of the specification could still act on a
  superseded line.
- An index from each duty to its topic would repeat what the topics' own headings and the task map
  already route, and would need the same upkeep as the specification.
- Generating the specification from the topics would add a tool to a repository that ships none,
  and the result would still be a second copy.

## Consequences and Boundary

To read every work duty, a reader reads the topics; the specifications no longer list them. Where
a specification needs a work duty, it cites the topic section that owns it. So a Change that adds,
alters or removes a work duty edits the topic, names the duty and what happens to it in its
proposal, and records it in the Changelog, with no specification delta for the duty. A duty that
only a specification stated, or stated more firmly, is either added to its topic or given up by the
department head before the specification text goes. The duties of contributors to this repository
stay where repository governance places them. The specifications had stated at SHALL many rules
that the topics state as fact; so that these keep their strength, the department head also decided
that the charter says such a rule binds like must. Apart from that sentence, the decision changes
no topic's wording. The specifications that restate shared ETHOS mechanisms rather than duties are
outside this record;
they follow the same idea, but each is judged on its own owner.

## Evidence and Revisit

The department head chose this on 2026-12-01 from the roadmap of an expert committee, which counted
50 requirements and 196 scenarios across six capabilities at commit `69c215c4` and found the
review-cadence difference. The work-practice specification had then 19 requirements, 72 scenarios
and 144 SHALL or SHALL NOT clauses, and 16 earlier Changes had carried a delta for it. Revisit if a
duty is found stated only outside the topics, or if a checked promise about duties proves to need
the duty text itself.
