# Design

## Context

See [proposal.md](proposal.md). The review lens checked the guides against the installed ETHOS
0.3.0-beta.3 command catalog. Its finding 1 rests on the operation contract: `publish.retire.probe`
takes `peer_ids`; `publish.retire.apply` takes only `authorize`, `expect_head`, `receipt_sha256`,
so a `--peer` on the apply is refused with `command_field_refused`. The recorded preview of
2027-01-01 also gives a next command with no `--peer`. Finding 2 is that the guides index says a
new uppercase placeholder adds its bullet there in the same edit, and `TREE_URL` has none.
Finding 3 is that `no_run` maps to `hosted_run_missing`, a blocking gap, while `unknown` and
`unacquired` are open gaps.

## Goals / Non-Goals

**Goals:**

- The three statements match ETHOS behaviour and the guide's own identifier rule.

**Non-Goals:**

- Re-checking the rest of the guides, which the lens reported clean.
- Editing an archived Change's design text.

## Decisions

### 1. Correct the sentence in its place

Each correction stays in its owning guide; the identifier bullet goes to the guides index's
Identifiers list, where the rule requires it.

## Risks / Trade-offs

- A future ETHOS release could change the retire apply contract → the guide follows the installed
  contract; the next release check re-reads it.
