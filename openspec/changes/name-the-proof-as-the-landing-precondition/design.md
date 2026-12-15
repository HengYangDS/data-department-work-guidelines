## Context

The proposal carries the reason and the measured cost. Two constraints shape the edit.
`openspec/config.yaml` is the `current_owner` of DR-0005's closure rule, so the task rules there are
where a Change's task contract is stated. And the rule must not repeat what that block already says —
that a Change never records its own landing, archive or Lane retirement as a completed task — but
place the proof, which the block leaves unstated.

## Goals / Non-Goals

**Goals:**

- One sentence in the artifact rules that puts the full proof among a Change's lifecycle preconditions,
  on its archive head, run once.

**Non-Goals:**

- Not changing `CONTRIBUTING.md`. Its "Prove and land" sequence stays as written; the tension is in
  the proposal's Impact, for a Change that can read the release steps at the same time.
- Not adding a repository check. Installed ETHOS refuses an unproved archive with
  `proof_not_proven`, so the precondition is enforced where the act happens.
- Not touching the block's other sentences or the other artifact blocks.

## Decisions

1. **Put the rule under `rules.tasks`, not in `context`.** It constrains what a Change's tasks may
   hold, which is that block's subject; `context` describes who owns what and how to read a figure.
2. **One sentence rather than a paragraph.** The block already forbids recording the landing, archive
   and retirement as tasks; the new rule names only the proof's place, so a second paragraph would
   restate the first.
3. **State the archive head, not "the proved head".** The archive commit is the one a Change lands,
   and the one ETHOS leaves pending until it is proved; naming it removes the choice that produced
   the extra proofs.
4. **Say where tasks end — the independent review and the check.** Without that clause a reader can
   still add a proof task beside the review; with it, the check is the last task a Change carries.

## Risks / Trade-offs

- **A reader who follows `CONTRIBUTING.md` alone still proves twice** → its sequence stays valid, and
  the next Change to the page can align the two; the cost is the one the 12-13 retrospective measured.
- **The sentence may be read as forbidding any proof inside a task** → it names the Change's own full
  proof; a task that records the result of one focused gate it needed stays as it is.
- **Rollback:** remove the one sentence; the block's other rules and the other blocks are untouched.

## Migration Plan

None. The rule binds Changes opened after it lands; an archived Change keeps its own record.
