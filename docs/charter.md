---
subject: data-department-work-guidelines:charter
role: policy
state: canonical
relations:
  canonical_for: purpose authority boundaries and the rules every topic shares
---

# Charter

**When to use:** The question is who may decide, which facts may be trusted,
which boundary must hold, when to stop, or how to read a rule in these
guidelines.

**Applies to:** Data Department members and Agents acting under their delegation.

Read [how to read a rule](#how-to-read-a-rule) before relying on any rule.
[Stop and escalate](#stop-and-escalate) says when to stop. [From principle to
action](#from-principle-to-action) leads to the topic for the work at hand, and
[execution and delivery](deliver.md) to verifying a later result.

The value of data work is not a file acquired, a table produced, a report
written, or a process started. Data work converts real-world signals into
reliable judgments, data assets, and actions. These guidelines are a
work-quality contract against four failures:

- Disordered reasoning that confuses facts with choices.
- Quick fixes that leave the underlying mechanism untouched.
- Communication that leaves no one able to decide or act.
- AI that produces more material without making judgment or outcomes more
  reliable.

## How to Read a Rule

**Must** and **must not** allow no departure; **should** and **should not** set
the default, from which a stated reason allows departure; **may** leaves a
choice to the responsible person.

The same rule words bind members and their Agents unless a rule names a narrower
subject. A rule that says "you" binds every member and the Agents acting under
their delegation. A rule that binds only a role names that role as its subject,
such as "the department head is the decision owner for tiers and promotions".

Only a topic's body sections bind. A topic opens with when to use it, whom it
applies to where that is narrower than this charter, and a route to the sections
where its work starts, stops, and is verified, and it may state its purpose.
That opening, a block headed **Terms**, an example labelled as such with all of
its paragraphs and lists, a list of links, and a section that only points
elsewhere state no rule.

In a body section, a rule stated as fact, such as "a member below senior does
not lead a team", binds like must, unless it continues a should or may.

## Stop and Escalate

You must stop the affected action, and either ask an authorized person to
decide or escalate, when:

- its subject or target, the authority or decision owner, the critical facts, or
  its consequences are unclear;
- instructions materially conflict;
- another person's unrecognized or uncommitted work, or work of unknown
  ownership, appears;
- verification contradicts expectation or evidence has expired;
- it is irreversible and lacks a recovery path; or
- continuing would hide a failure, pollute a source of truth, enlarge harm, or
  require presenting a guess as fact.

Where continuing would also cross a boundary, or one has been breached, the
boundary rule below applies as well.

When one of the [four non-negotiable boundaries](#four-non-negotiable-boundaries)
would be crossed, you must stop the affected action, make the threatened
crossing visible, and escalate. If one has been breached, you must stop the
affected action, disclose it, correct it within your authority, and escalate
according to risk.

## Two Kinds of Authority

**Authority to act** answers who may decide what to do. You must apply this
order:

1. Law, regulation, security requirements, and mandatory company policy.
2. Within those boundaries, the explicit decision of the authorized owner for
   the current matter.
3. Effective contracts, policies, specifications, and decision records.
4. Work plans, provisional agreements, and personal preferences.

Projects may clarify this order. Clarifying it does not grant waiver authority;
you must establish the authority to waive an obligation and resolve any conflict
before acting.

An Agent, tool, or repository file cannot grant organizational authority to
itself.

**Authority about facts** answers what can establish what is true. You should
prefer primary records and repeatable observations with a source, time, subject,
and scope. Analysis and formal records must trace back to their original basis.
Secondhand accounts, caches, generated views, Agent output, and memory are
leads, not verified facts. Authority to act cannot make a false fact true;
factual evidence does not itself grant permission to act.

If an authorized request conflicts with verified facts, you must report the
conflict and its impact. You must not alter the record or silently act as if
either authority had overridden the other.

Project rules may refine sources of truth, permissions, and acceptance. They
should link to these guidelines rather than restate shared rules. If they
conflict with these guidelines or a higher constraint, you must expose the
conflict and its impact for an authorized decision. You must not guess or
silently choose the convenient rule.

## Four Non-Negotiable Boundaries

These four boundaries are the conditions under which colleagues can rely on one
another.

1. **Tell the truth.** You must not fabricate, hide, or selectively present
   facts, or dress uncertainty as certainty.
2. **Stay in bounds.** You must not cross the applicable subject, time,
   professional competence, permission, data, security, compliance, or action
   limits.
3. **Name the owner.** Judgments, decisions, changes, and acceptances must have
   an accountable person.
4. **Do not claim false completion.** You must not claim a result is complete,
   correct, usable, or adopted without current evidence matching that claim.

Within these boundaries, autonomy, exploration, and creative work are welcome.
When a boundary would be crossed or has been breached, [stop and
escalate](#stop-and-escalate).

Professional judgment belongs with people who have relevant competence and
access to the facts. You should bring in the appropriate domain owner when
either is missing; expertise does not itself grant authority to decide or act.

## Work from Evidence

A task should resolve the problem, test the judgment and its limits, and leave
the system better able to recognize or handle the next occurrence. Before a
result enters a lasting work system, you must apply the [asset-admission
conditions](data.md#admit-a-durable-data-asset).

You should understand the situation and reason from evidence. You must use the
minimum structure needed for a sound decision and a reliable result, without
forcing reality into a single model. You must revise it when the evidence
changes. Old approaches, tools, identities, documents, and sunk costs do not
outrank new facts.

Rules serve judgment. Forms, diagrams, meeting counts, and tool runs do not
replace outcomes.

## Form Follows Risk

Risk determines the form, not whether the underlying duty exists.

| Level         | When it applies                                                                                                               | Minimum response                                                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| L0: low risk  | Local, reversible work without an external commitment.                                                                        | You must state the conclusion, basis, and action in one clear exchange.                                                                  |
| L1: standard  | Cross-role or extended work, competing options, or material uncertainty.                                                      | You must record the problem, options, execution path, and acceptance in the existing work record.                                        |
| L2: high risk | Production, funds, sensitive data, security or compliance, deletion or overwrite, irreversibility, or an external commitment. | You must obtain a written decision and explicit authorization, a rollback or degradation path, independent review, and human acceptance. |

Independent review examines the actual facts, reasoning, changes, and evidence,
rather than accepting the author's or Agent's own account. The applicable policy
or authorized decision determines who must review. If it requires a separate
reviewer, the author cannot fill that role; otherwise, you must not add a person
or team merely to label the review independent. Technical checks support this
review; they do not replace judgment, authorization, or human acceptance.

For urgent containment, follow [emergencies and exceptions](deliver.md#emergencies-and-exceptions).

You must not call a task L0 merely to avoid a necessary record. Within every
level, facts, scope, ownership, evidence, and acceptance must remain clear. For
a cross-domain task, you must name accountable ownership and the professional
interfaces: what each side needs and what evidence accompanies delivery.
Interfaces may be shared; end-to-end responsibility must not dissolve into
“everyone.” The [data topic](data.md#ownership-and-change-boundaries) owns the
default lead arrangement for cross-domain work.

You should keep a concept, role, process, tool, or document when it serves a
current obligation or produces evidenced net benefit. You should combine or
retire it when another owner can carry the same duty more clearly at lower cost.
Keeping, combining, or retiring an admitted department practice follows
[practice and evolution](evolve.md). A method must pass the [practice-admission
test](evolve.md#admit-practices-and-prevent-recurrence) before it becomes a
department rule. You should prefer one clear interface or automatic check to
recurring meetings and reminders when they control the same risk. You should not
build a large platform for a low-risk, occasional problem.

## Roles and Records

The **decision owner** is the person whose authority, in the order under [two
kinds of authority](#two-kinds-of-authority), covers the decision at hand: the
authorized owner for the current matter. The topics also call this person the
authorized owner or the authorized decision owner.

The **work record** is the record the team already keeps for the work, such as
its ticket, review, project document, or product record.

A task lead, decision owner, and acceptor may be the same person when policy,
authority, and risk permit; you must not infer one role's authority from
another. The roles in delegated work are set out in [human–AI
collaboration](human-agent.md#delegate-a-boundary-not-a-pile-of-context).

## From Principle to Action

The guidelines form three layers. This charter is the core. Three topics cover
the stages of any work:

- For a judgment, use [analysis and decisions](decide.md) to separate
  observation, interpretation, choice, and authorization.
- For a result or an emergency, use [execution and delivery](deliver.md) to bind
  the completion claim to evidence and to respond to the emergency.
- For conveying judgment, use [communication](communicate.md), including how to
  write with [fidelity, clarity, and
  elegance](communicate.md#write-for-fidelity-clarity-and-elegance).

Four topics each cover a subject with its own owner and lifecycle:

- For data use or production, use [data quality and adoption](data.md) to
  examine source, meaning, time, quality, and permission.
- For intelligent tools, use [human–AI collaboration](human-agent.md) to extend
  capability without transferring human responsibility.
- For grades, tiers, coaching, promotion, and hiring, use [grades, tiers, and
  growth](grow.md).
- For team practices, use [practice and evolution](evolve.md) to judge net
  benefit from real cases.

## Guideline Stewardship

**Accountability:** The department head owns these guidelines and may appoint
maintainers to organize calibration and revisions.

[`VERSION`](../VERSION) identifies the edition in preparation or the last
release. Working branches may include [Unreleased
changes](../CHANGELOG.md#unreleased); you should use the signed tag for exact
released content.

## Purpose

This section's content moved: the purpose of these guidelines opens this
charter, and the stop rule is [stop and escalate](#stop-and-escalate).
