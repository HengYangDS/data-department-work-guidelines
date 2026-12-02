# Design

## Context

See `proposal.md` (Why). Every line number here is at `b867b7ab`. The department head decided the
four questions on 2026-12-02 by accepting the recommendation put to him for each; the questions and
recommendations are kept in local evidence.

## Goals / Non-Goals

**Goals:** each of the four places names whom it binds, or states its condition once, as decided.

**Non-Goals:**

- Who tells the person responsible for the affected work when the discoverer notifies a data or
  production owner who is someone else. Step 1 now says that the two can differ; adding a duty to
  notify was not decided, and is put to the department head (see Risks).
- The charter's sentence on keeping, combining or retiring a concept, role, process, tool, or
  document (`docs/charter.md` lines 178 to 180) keeps "you": the decision named only
  `docs/evolve.md` lines 45 to 46. Under the charter "you" binds every member, so every member still
  should retire a document, a department rule included, when another owner can carry its duty. That
  overlap is put to the department head (see Risks).
- The task map's entry "Improve a practice" (`docs/README.md` lines 79 to 81) states no rule and
  stays.
- The emergency section's other "you" sentences (`docs/deliver.md` lines 148 to 155: honest report,
  containment before the record, what to record) keep binding everyone who acts in the emergency.

## Decisions

### D1: Emergency follow-through

Line 155 to 156 becomes "Once risk is controlled, the person responsible for the affected work must
verify the correction on affected data and dependent uses, complete the record, and review the
cause." Step 1 becomes "... and notifies the responsible data or production owner: the domain or
production owner of the affected data, which can differ from the person in step 2", with the
link `data.md#ownership-and-change-boundaries`. Data quality and adoption defines the domain owner
of every data item, and its production owner once it enters production (lines 206 to 216); by
default each is a function, such as development and production for tick data. The person in step 2
owns the affected work, usually the task lead. They can coincide; the text no longer implies that
they always do.

### D2: Who establishes need before admission

Lines 24 to 25 become "Whoever proposes a rule, template, tool, Agent workflow, or platform
mechanism as department practice must establish, before it is admitted:". The three bullets and the
sentence after them are unchanged: the department head or an appointed guideline maintainer decides,
and still requires a bounded trial, an owner and evidence of net benefit.

### D3: Who retires a rule

Lines 45 to 46 become "The department head or an appointed guideline maintainer should retire a rule
that has lost its subject, has no user, duplicates a source of truth, or costs more than it returns;
anyone may propose its retirement." The same two roles admit a practice under D2's paragraph, and
the Quarterly review (line 150) already asks them to keep, revise or retire practices.

### D4: One copy of the same-person condition

The charter's sentence (lines 197 to 198) reads "A task lead, decision owner, and acceptor may be
the same person when policy, authority, and risk permit; you must not infer one role's authority
from another." It keeps its list of roles.

Human–AI collaboration (line 89) and data quality and adoption (lines 228 to 229) speak of other
lists: the executing member and the acceptor of delegated work, and the accountable owner, decision
mandate and acceptor of L1 or L2 work. Each keeps its list and takes the conditions by a link:
"under the conditions in roles and records", with the link `charter.md#roles-and-records`. The
charter's list is not widened to cover theirs; the link carries only the conditions.

Human–AI collaboration also says "A task lead may also decide or accept when authorized" (line 64),
a fourth copy that the question to the department head did not count. It holds the charter's own
three roles under a weaker condition, authority alone, so leaving it would keep two conditions for
the same roles. It takes the same link: "A task lead may also decide or accept under the conditions
in roles and records".

## Risks / Trade-offs

- [The discoverer stops completing the record when the responsible person is someone else] → That
  is the decided intent; the discoverer still contains and notifies, and the honest-report and
  record-what-was-decided sentences still bind whoever acts.
- [When the discoverer notifies a data or production owner who is not step 2's person, step 2's
  person may never hear of the emergency, yet is the only one bound to follow through] → Not
  decided; put to the department head as a question after this Change: whether the discoverer, or
  the notified owner, must also tell the person responsible for the affected work.
- [Every member still should retire a document, a department rule included, under the charter's
  lines 178 to 180, while practice and evolution now gives retiring a rule to two roles] → Not
  decided; put to the department head as a question after this Change: whether the charter's
  sentence names the owner of the thing, or leaves department rules to practice and evolution.
- [Human–AI collaboration's roles gain three conditions, and its task lead gains policy and risk] →
  The decided option; the department head was told the cost as two conditions on one sentence, and
  the report after this Change corrects it to three conditions on two sentences.
- [A member who is not the department head or an appointed maintainer can no longer retire a rule] →
  The decided intent; anyone may propose it.
