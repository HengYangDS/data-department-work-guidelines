---
subject: data-department-work-guidelines:deliver
role: policy
state: canonical
relations:
  canonical_for: execution validation completion claims and emergency response
---

# Execution and Delivery

**When to use:** Before acting, reporting progress, accepting work, or claiming
completion, and when an urgent failure or breach needs containment.

For urgent containment, go to [emergencies and
exceptions](#emergencies-and-exceptions). Before changing anything, [check the
commitment](#before-acting). To report or accept a result, [apply the completion
conditions](#close-the-work).

## Before Acting

You must make the commitment, owner, and completion condition visible first. The
form may shrink with risk; the chain of trust must not skip a link. [Stop and
escalate](charter.md#stop-and-escalate) says when to stop.

> Authorized person and subject → commitment and boundary → bounded action →
> current evidence → bounded claim → acceptance and learning.

These questions make the commitment visible:

- **What is being done, and why now?** Deliverable, purpose, target, success
  criteria, scope, and non-goals.
- **Who is responsible?** Task lead, collaborators, authorized decision owner,
  and acceptor.
- **How will it proceed?** Critical path, dependencies, milestones, deadline,
  and observable checkpoints.
- **What will it take?** Resources, costs, and constraints.
- **What if it goes wrong?** Triggers to pause, degrade, roll back, or hand
  control to a person.

You must check the actual target location, version, environment, current state,
concurrent work, and recovery path before making a change. You must expose
critical-path blockers when observed; you must not wait for dependent work to
fail. Activity volume and “active progress” are not state changes. If scope or
risk materially changes, you must return to the authorized decision owner. You
must record the change and the decision that resolves it in the existing work
record so collaborators work from the same commitment.

These duties can share one work record. [L0 work](charter.md#form-follows-risk)
may close in one exchange. For L1 and L2 work, you must keep the record that the
[charter's risk levels](charter.md#form-follows-risk) require in the existing
work record, and follow their safeguards.

## Close the Work

You must not say “complete” unless **all** conditions hold:

- The deliverable is at the agreed location.
- Every completion criterion is satisfied.
- Current verification matching the claim has run and passed.
- Risks, limits, uncovered cases, and follow-up ownership are recorded.
- The agreed [lifecycle state](#name-the-state-not-the-effort) is reached.
- When human acceptance is required, an authorized person has accepted the
  result.

A nearby state or a planned check does not satisfy this gate.

For L1 and L2 work, you must leave the material decision, actual result, limits,
and remaining owner in the existing work record. Without a reviewable record,
you must not say the organization has learned from the work.

Before calling [L1 or L2](charter.md#form-follows-risk) or repeated work
complete, you must leave the necessary test, monitor, rule, or recovery path in
the existing system of responsibility so the next occurrence is found earlier
and judged more easily. You should not create an unconsumed evidence directory
or report to prove effort.

For data delivery, see
[data quality and adoption](data.md); for this repository's source lifecycle,
see [Contributing](../CONTRIBUTING.md).

## The Working Loop

1. **Frame** the subject, outcome, and limits.
2. **Analyze** facts, the model, and alternatives.
3. **Decide** within authority.
4. **Execute** bounded action.
5. **Verify** current evidence.
6. **Learn** what to retain, revise, or retire.

These actions guide the work. When evidence or risk changes, you must review the
affected judgment. You must frame the task again when the subject, outcome, or
boundaries change; you should retain verified parts whose inputs and conditions
still hold. You may combine or revisit actions as needed, preserving every
applicable duty above.

## Name the State, Not the Effort

| State                 | What it permits you to say                                                                          |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| Unframed              | The problem, scope, or completion condition is still missing.                                       |
| Planned               | A route and owner exist; execution has not happened.                                                |
| Executing             | Work is under way; the result has not passed verification.                                          |
| Blocked               | A prerequisite prevents the affected action; you must name the gap, its impact, and the escalation. |
| Awaiting verification | The deliverable exists, but the agreed checks have not passed.                                      |
| Verified              | Checks passed for a stated subject, version, environment, and limit.                                |
| Accepted              | An authorized acceptor confirmed the agreed result.                                                 |
| Published             | The result reached the agreed publication destination; use remains unproved.                        |
| Effective or in use   | The result operates or is used at the agreed target; you must state what was observed.              |

You must not rename “executing” as “almost done,” infer publication from
verification, or infer actual use from publication. A blocked task can contain
useful work; the affected action stays blocked until its prerequisite is
satisfied. You may continue independent, authorized work that does not depend on
that prerequisite.

## Evidence Sets the Limit of the Claim

Every completion claim must answer: **What is claimed, about which subject and
version, verified when, by whom, using what method, covering what, and leaving
what unproved?** Evidence must be current, reviewable, and matched to the
claim's scope. When evidence is missing, you must narrow the claim rather than
inflate the wording.

| What was observed                                | What it does not establish by itself                                          |
| ------------------------------------------------ | ----------------------------------------------------------------------------- |
| A draft exists, a command runs, or a test passes | Review, overall correctness, or acceptance.                                   |
| A sample or rehearsal passes                     | Complete correctness or actual execution.                                     |
| A dry-run succeeds                               | The actual action occurred.                                                   |
| A content digest matches                         | The content is semantically correct or fit for its intended use.              |
| A local environment passes                       | A remote, production, or hosted environment passes.                           |
| A change is merged                               | It was published at the agreed destination.                                   |
| A revision is published                          | It took effect, was adopted, or produced the intended outcome.                |
| An Agent reports completion                      | The work is complete or a member verified and accepted responsibility for it. |

## Emergencies and Exceptions

When a data error, production failure, or permission or compliance breach
threatens data, production, downstream use, or compliance:

1. **Whoever discovers it** takes containment steps within their existing
   authority and notifies the responsible data or production owner: the [domain
   or production owner](data.md#ownership-and-change-boundaries) of the affected
   data, who can differ from the person in step 2. Whoever discovers it also
   notifies the person in step 2.
2. **The person responsible for the affected work**, usually the task lead, owns
   the response and follow-through. They must preserve the inputs and versions
   needed to establish the impact and verify a correction. If the response needs
   further permission, they must escalate to the decision owner.

The [four non-negotiable boundaries](charter.md#four-non-negotiable-boundaries)
still apply: you must report known facts and uncertainty honestly, keep
responsibility explicit, and observe permission and compliance limits. Urgency
does not make an uncertain result reliable or grant authority to act.

You must contain the impact before completing the record when recording first
would delay the response. You must record who decided what, the facts and
authority they used, the measure's expiry, takeover owner, and rollback
condition. Once risk is controlled, the person responsible for the affected work
must verify the correction on affected data and dependent uses, complete the
record, and review the cause. Repeated emergency exceptions of the same kind
must be handled as a [mechanism
problem](evolve.md#improve-the-existing-mechanism).

Restoring shared or production data follows the requirements for [changing shared
or production data](data.md#change-shared-or-production-data).
