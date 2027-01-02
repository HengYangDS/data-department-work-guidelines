---
subject: data-department-work-guidelines:human-agent
role: policy
state: canonical
relations: {}
---

# Human–AI Collaboration

**When to use:** When a member delegates search, analysis, drafting, changes,
tests, or review to an Agent.

To assign work, [set the delegation
boundary](#set-the-delegation-boundary). Before acceptance, [check
the actual output](#check-agent-output). If work stops, [preserve a usable
handoff](#report-and-preserve-a-handoff). What an Agent checks before acting is
in [Agent execution](#agent-execution).

Agents extend people's capacity to investigate, reason, and act within a
delegated boundary.

## Set the Delegation Boundary

People retain direction, authorization, decisions, and responsibility for
consequences. An Agent is a software system that executes or reasons under a
member's delegation; it is not a member and is not a source of organizational
authorization.

A delegation of [L1 or L2 work](charter.md#form-follows-risk) states:

- **Purpose and scope:** Goal, decision it supports, current authority to act
  and sources of truth, subject, scope, and non-goals.
- **Deliverable:** Format, destination, audience, and level of detail.
- **Constraints and permissions:** Time, security, compatibility, and cost
  limits; permitted and forbidden actions.
- **Verification and handoff:** Acceptance, checkpoints, stop conditions, and
  interruption handoff.

A low-risk task can be stated briefly. A high-risk one names the owner, recovery
path, and who approves irreversible actions.

If missing context does not materially affect direction, safety, or authority
to act, the Agent should continue with reasonable stated assumptions; the [stop
rule](charter.md#stop-and-escalate) says when it must stop instead.

> **Illustrative delegation:** “Compare the vendor's earlier and revised price
> snapshots for the stated research cutoff. Work read-only. Report the source
> and observation time of each value, the differences, and what cannot be
> verified. Stop if the earlier snapshot is missing or a production write would
> be needed; do not approve the data for use.”

| Role             | May do                                                                    | Retained duty or limit                                                                                                                   |
| ---------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Task lead        | Clarify the goal and boundary; coordinate work, resources, and decisions. | Goal, boundary, risk, final judgment, end-to-end result, and escalation.                                                                 |
| Decision owner   | Decide the matter within their authority to act.                          | Must record the decision and its reason as [analysis and decisions](decide.md#record-the-choice-and-next-action) requires.               |
| Executing member | Decompose, delegate, implement, integrate, and verify.                    | Must understand and check Agent output before submission.                                                                                |
| Agent            | Search, reason, draft, implement, test, review, and present options.      | Must not make commitments on people's behalf; for its authority to act, see [two kinds of authority](charter.md#two-kinds-of-authority). |
| Reviewer         | Carry out [independent review](charter.md#form-follows-risk).             | Should state findings and limits; review alone does not authorize action.                                                                |
| Acceptor         | Confirm agreed completion when authorized.                                | Must make the acceptance decision after examining the actual work.                                                                       |

The task lead remains responsible for the judgment submitted with delegated work
and its end-to-end result. That judgment does not replace the [professional and
use decisions](data.md#assign-modeling-and-lifecycle-decisions) owned by others.
A task lead may also decide or accept under the conditions in [roles and
records](charter.md#roles-and-records).

**The person who calls an Agent owns its context, permissions, verification, and
result.**

Submitting Agent-assisted work means the member has understood and checked the
result and accepts responsibility for its consequences.

## Execute and Verify

1. The member gives the Agent the scope, stop conditions, and acceptance criteria.
2. The Agent works within that scope and returns the work, sources, results, and limits.
3. The member checks the actual work and evidence, then submits the checked work
   and evidence to the authorized acceptor.
4. The authorized acceptor checks the work and evidence against the agreed conditions.

| Conditions | Response                                                                                     |
| ---------- | -------------------------------------------------------------------------------------------- |
| Unmet      | The acceptor must return the work to the member for revision within the delegation boundary. |
| Met        | The acceptor must accept the work, record acceptance, and hand off the result.               |

These roles may belong to the same person under the conditions in [roles and
records](charter.md#roles-and-records). People retain direction, authority to act,
and responsibility; delegation and acceptance do not expand permission or transfer
responsibility.

### Check Agent Output

A member checks the actual work behind the Agent's prose summary:

- The member must confirm the correct authority to act and current state, true
  and complete current inputs, and clear separation of the [six
  meanings](decide.md#keep-six-meanings-distinct).
- The member must compare actual changes with the agreed and reported scope and
  must inspect counterexamples, risks, non-goals, and uncovered cases.
- The member must confirm that verification actually ran against the current
  version and correct environment, the completion claim stays within its
  evidence, and the decision owner explicitly approved high-risk actions.
- The member should preserve reviewable outputs, evidence, and follow-up
  ownership.

Even checked Agent output becomes a durable team fact only when
its underlying source and limits are recorded in the source of truth for
that work.

## Agent Execution

An Agent must first confirm the task, target, current state, responsible person,
and applicable local rules; repository work also starts at the [Agent
entry](../../AGENTS.md) and requires the exact root. It must make the goal,
scope, non-goals, and completion condition clear. It should
restate them when needed to resolve ambiguity or keep collaborators aligned.

It keeps the [six meanings](decide.md#keep-six-meanings-distinct) distinct as
analysis and decisions requires. It must build the [smallest sufficient
model](decide.md#use-the-smallest-sufficient-model) before expanding detail;
load only relevant material; and advance in reversible, verifiable steps within
its authority to act and agreed scope, without incidental changes.

Before making a change, it must check the conditions in
[before acting](deliver.md#before-acting). For extended or interrupted work, it
must keep the state needed to continue in the existing work record.

Agent memory and output are [clues](charter.md#two-kinds-of-authority). The
Agent must check a source against the original, version, time, and applicable
scope, and check whether the inputs are complete enough for the decision.

It must run current checks that match the claim and read their complete results
before summarizing. It must keep the command, target, exit status, and decisive
output with the producing task; success excerpts do not replace inspection of
warnings, omissions, or failures elsewhere in the selected results. It should
test or review code, analysis, and documents in proportion to risk.

### Parallel Work

You must not use multiple Agents in parallel unless independent questions,
paths, or review angles can be separated. You should default parallel work to
independent read-only research, review, or cross-checking.

You must give each subtask explicit inputs, outputs, scope, stop conditions, and
ownership. You must name an integration owner to resolve conflicts, remove
duplicates, verify the combined result, and make the final judgment. Multiple
Agents must not edit the same source of truth or worktree without coordination.

A majority opinion is not evidence; you should resolve disagreement against
facts and criteria. You must not close, overwrite, or clean up work of unknown
ownership.

## Stop and Handoff

The [stop rule](charter.md#stop-and-escalate) binds an Agent as it binds a
member.

### Report and Preserve a Handoff

A completion report names the [delivery state](deliver.md#report-the-state-reached)
reached and gives:

- **Work:** Goal, scope, target, version, and actual changes.
- **Verification:** Method, result, execution time and environment, and where
  the evidence can be inspected.
- **Limits:** Risks, limits, assumptions, unresolved questions, and any
  acceptance still needed.

A report that claims completion also answers what [every completion
claim](deliver.md#evidence-sets-the-limit-of-the-claim) must answer.

Partial work names its affected scope and the delivery state reached.
[Deferral](decide.md#decision-readiness) is a decision state; you must record it
as that topic requires. Neither a partial-work report nor a deferral replaces a
completion check. You must
state what remains incomplete and should state why; you should distinguish a
missing dependency from work that has not been attempted.

You must end with the next action, stated with what the Action row of the [six
meanings](decide.md#keep-six-meanings-distinct) lists.

On interruption, you must preserve state, uncommitted work, attempts and
failures, the recovery steps, and retries known to be ineffective.
