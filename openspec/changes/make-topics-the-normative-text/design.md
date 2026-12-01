# Design

## Context

See proposal.md for why. DR-0007 records the decision and its alternatives; this design covers how
the removal keeps every duty. Read at `fb0db667`.

Four agents, each briefed for this Change, took a part of the removed text, every requirement and
scenario line of `work-practice` and of the two removed guidance-discovery requirements, and found
the topic section that states the same obligation, reading the topics themselves. They compared
actor, action, strength, condition and limit. Every obligation not listed under D3 is stated in a
topic with the same meaning, either with must, should or may at least as strong, or as a rule
stated as fact, the kind of sentence D4 describes. Lines that describe
the guidance's own presentation, review or history were classed as not a duty; D2 says where they
go. An independent review sampled about 45 removed obligations and found the same, apart from the
rows it added to D3 and the examples it added to D4.

## Goals / Non-Goals

**Goals:** after archive, no specification restates a work duty of members and Agents; every
removed obligation is either stated in a topic, or listed under D3 or D4 with the department head's
disposition.

**Non-Goals:** changing any duty's wording, except as the department head decides under D3 and D4;
the duties of contributors to this repository, which repository governance owns;
the mechanism specifications (`quality`, `verification`, and the mechanism parts of `publication`
and `repository-governance`); reader-route repairs; skills.

## Decisions

### D1. Remove the restatements instead of ranking them

DR-0007 sets this. A rule that the topic prevails would settle conflicts but keep every duty change
written twice. `work-practice` is retired with `retire_capabilities: true`, as
`retire-maintenance-toolkit` retired `tool-supply` on 2026-10-29.

### D2. Keep the reader-route promises in guidance-discovery

Three removed scenarios promise readers a route or a form, not a duty: "A compact reading form
preserves the work", "A work question leads only to a broad topic" and "A reader opens a topic or
the repository". They join "Task-oriented guidance discovery" unchanged. The removed requirement's
own text also promised that topics expose start, stop and verification cues without duplicate cards
or a monolith; a new scenario there keeps those words. The removed scenario "A high-risk task
enters the route" promised that the task's six boundaries can be found without reading unrelated
topics; a new scenario keeps that promise, while the L2 floor it also named is a duty of the
charter. That the analysis and delivery routes refer to the charter's risk levels is a duty, stated
at `docs/deliver.md:25-28`.

The work-practice scenario "Another page restates the principle in its own words" promises how the
repository's own text owns one definition, not a duty of members and Agents; it moves to "Unique
normative owner" unchanged. The comparison with the retired guideline stays with "Semantic coverage
requires editorial review"; the review of a current rule is a maintainer's duty and is listed in D3.

"Unique normative owner" gains the decision: a work duty's owner is its topic section, and
specifications are among the texts that cite it and do not restate it. Its new scenario is the
check a reviewer can run on a later Change. In "Reading guidance is independent of tool
installation", the first sentence becomes a promise of the repository instead of a duty of members
and Agents; the rest is unchanged.

### D3. Where the topic and the removed text differ

The topic is stricter than the removed text in five places (work-practice 373-374, 593-595, 689,
703-704 and 715-717); there the topic prevails, as DR-0007 says, and nothing is lost. The
differences the other way are below, one row each, with two lines in one row where they say the
same. The class is this Change's reading:

- **Strength**: the specification says SHALL where the topic says should, or lists the item
  without a rule word of its own under a broader must. The specs rule in
  `openspec/config.yaml` asks for each requirement to be a SHALL or MUST obligation, and OpenSpec's
  spec-driven schema says "avoid should/may", so defaults were mostly written as binding.
- **Scope**: the topic limits the duty on purpose, by risk level or condition.
- **Edge**: the specification spells out a case or detail that the topic's general rule decides or
  leaves open.
- **Older**: a later revision of the topic widened the rule; the specification kept the earlier
  text.
- **Spec only**: a limit or explanation that no topic states.

| Removed text | Difference | Topic | Class |
| --- | --- | --- | --- |
| work-practice 31-33 | Problem framing always names scope | `decide.md:47-51` should, L1 and L2; Agents must (`human-agent.md:116`) | Scope |
| work-practice 164-165 | Values are replaced and the analysis rerun before the result supports use admission | `data.md:73-74` must replace or exclude and rerun, with no point in time; "before requesting use admission" only in the worked decision (`data.md:158-160`) | Edge |
| work-practice 190-192 | Periodic review inspects samples with the practices' users | `evolve.md:175`, quarterly row only | Edge |
| work-practice 205-208 | Review addresses mechanisms, not ranking people | `evolve.md:156-157`; no rule on a metric used in individual feedback | Edge |
| work-practice 222-226 | Prevention kept at its existing owner | `evolve.md:71-73` must choose the lightest form; keeping it at its existing owner is should | Strength |
| work-practice 229-230 | Practice admission needs an observed failure | `evolve.md:16-17` also admits a substantiated risk or obligation | Older |
| work-practice 275-276 | Plans name resources, costs, milestones and checkpoints | `deliver.md:38-41`, a question list under the must at `deliver.md:14` | Strength |
| work-practice 296 | Plans show cost and intermediate commitments | as above | Strength |
| guidance-discovery 214-219 | A plan that omits costs or checkpoints misses a duty | as above | Strength |
| work-practice 359 | Feedback revisits judgments through exploration | `data.md:107-109` must revisit, without "through exploration" | Edge |
| work-practice 404-405 | The data functions are not every department job | no topic; `data.md:176-177` says they are not an organization chart | Spec only |
| work-practice 441-442 | A passing local test does not replace an unresolved consumer migration | `data.md:325-326` passing checks cannot grant acceptance or release; consumer migration only in the worked change (`data.md:287-292`) | Edge |
| work-practice 417 | Data role assignments add no team or approval step | `data.md:195-196`, `226-227` cover records only | Edge |
| work-practice 493-494 | Confirm the boundary without a recital or extra record | `human-agent.md:114-117` should restate when needed; `deliver.md:73-74` should not | Strength |
| work-practice 505 | Recurring intervention requires a management-system correction | `evolve.md:208-210` should repair it before blaming the member | Strength |
| work-practice 532-533, 622-623 | Source checks do not establish elegance or equivalence | `communicate.md:108-109`, `166-168` for drafts; checks only in `governance/checks-and-ci.md:58-59` | Edge |
| work-practice 546-547 | A shorter version is tested for clarity | `communicate.md:166-168` must preserve facts; no clarity test | Edge |
| work-practice 592-593 | Review cadence is the active-work default | `evolve.md:168-169` should use these defaults | Strength |
| work-practice 640 | Every Agent delegation names format, destination, audience, detail | `human-agent.md:29`, L1 and L2 work | Scope |
| work-practice 646-647 | Boundary confirmed without another recital | `human-agent.md:117` should restate when needed | Strength |
| work-practice 646-647 | No extra work record to show compliance | `deliver.md:25` for L0 only | Edge |
| work-practice 649 | Continuation state kept in the existing work record | `human-agent.md:126-127` for Agents; members must preserve state on interruption (`197`) without naming where | Edge |
| work-practice 653 | Every piece of work is judged by a work score | `grow.md:30` "where scoring is used" | Scope |
| work-practice 695-696 | The tier shows the member where they stand | `grow.md:16` should | Strength |
| guidance-discovery 85-95 | A rule inherited from an earlier draft is reviewed and disposed of | `evolve.md:44-45` should retire; `evolve.md:221-224` maintainers state reason and evidence, without a modal word | Strength |
| guidance-discovery 117-118 | Assess purpose, authority and cost of a practice | `charter.md:133-134` should; authority not named | Strength |
| guidance-discovery 175-176 | A task without an accountable person needs no new role, gate or report | no topic; `human-agent.md:160-164` stop and escalate | Spec only |
| guidance-discovery 201-202 | A reversible overwrite is still L2 | `charter.md:114` lists overwrite in L2 without exception; no sentence on reversibility | Edge |
| guidance-discovery 264-265 | Report a conflict with a commitment to its owner | `charter.md:68-69` names a request and no recipient | Edge |
| guidance-discovery 362-363 | Repeated weak signals get an immediate review | `evolve.md:49-53` must check pattern before a remedy; not "immediate" | Edge |
| guidance-discovery 364 | The periodic floor never postpones escalation | `evolve.md:164-165`, `181-182` for high-risk or urgent signals | Edge |
| guidance-discovery 381 | A scheduled review never delays a correction | `evolve.md:165` containment or a decision | Edge |

Line numbers of removed text are those of `openspec/specs/<capability>/spec.md` at `fb0db667`;
topic lines are those of `docs/` at the same commit. The rows for work-practice 164-165 and
441-442 follow from the charter's limit "outside examples" (D4): their fuller statement is only in
a worked example. The row for guidance-discovery 175-176 over-lists: similar limits elsewhere were
counted as covered where a topic states its lightest-form rule.

Disposition: on 2026-12-01 the department head chose that every difference stands as its topic
states it; no topic changes for D3. The two rows that follow from "outside examples" were added
after that choice was put and are of the same kind; they stand the same way.

### D4. Rules a topic states without must, should or may

The charter defines how must, should and may bind (`docs/charter.md:104-108`), but not a rule stated
as fact, such as "A member below senior does not lead a team" (`docs/grow.md:88`) or "Pay follows
the grade and attainment" (`docs/grow.md:290`). The topics state many rules this way. The removed
text stated those it covered at SHALL; once it goes, how firmly such a sentence binds rests on the
reader. The decision concerns the whole kind of sentence, not a list. The mapping found at least these, by removed
work-practice line, and the review added 613-614, 770, 771, 773 and 786-787:

- `grow.md`: 653-656, 668-673, 687-689, 723-724, 726-727, 752-753, 765-766, 772, 784-785, 800-802,
  857-859, 873-875.
- `evolve.md`: 186-187, 197-198, 237-240, 258-260, 266-268, 468-469, 476-477, 484-485, 585-586,
  636-639, 646-648.
- `human-agent.md`: 16-17, 100-102, 119-120. `data.md`: 430-431, 439-440, 447, 450-452.
  `communicate.md`: 470-471, 503-504. `decide.md`: 62-63.

The department head decides whether the charter says how such a sentence binds, or each is
rewritten with a rule word (task 1.4).

Disposition: on 2026-12-01 the department head chose the charter. Its Form Follows Risk section
says that, outside examples, a rule stated as fact binds like must, unless it continues a should or
may. The rules the removed text stated at SHALL bind as firmly as before. A rule stated as fact that
no specification stated now also binds like must; that is a change of duty, weighed when the SemVer
increment is judged. The two limits keep an illustrative case, such as `docs/data.md:255-269`, and
the items that continue a should, such as `docs/grow.md:249-253`, from reading as must. Telling a
rule from a plain description is left to the reader, as it was.

### D5. Carry the decision to authors through the OpenSpec rules

Two rules in `openspec/config.yaml` apply DR-0007 where artifacts are written: a proposal names each
work duty it adds, alters or removes, with its topic section; a specification cites the topic that
owns a work duty instead of restating it. This stops a restatement while it is written rather than refusing it
afterwards.

## Risks / Trade-offs

- [A reader used the specification as a list of duties] → The task map routes to each topic, and
  every earlier edition keeps the specification at its tag.
- [A later Change wants a removed scenario as an example] → It reads it in Git history and states
  any duty it needs in the topic.
- Trade-off: unless the department head decides otherwise, the topics' general rules decide the
  cases in D3 without the removed text's extra precision, in exchange for one text that cannot part
  from itself.
