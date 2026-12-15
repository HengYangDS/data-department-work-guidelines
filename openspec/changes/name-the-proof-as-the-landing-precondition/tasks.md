## 1. State the rule

- [x] 1.1 Add the rule under `rules.tasks` in `openspec/config.yaml`: the full proof is a landing
      precondition, not a task; a Change's tasks end at the independent review and the repository's
      own check. Done when the block reads the new sentence and its other rules are unchanged.
      Met: `openspec/config.yaml:50`; the diff adds one bullet and touches no other line of the block.
- [x] 1.2 Record the rule in `CHANGELOG.md` under Changed. Done when the entry names no convention
      version and agrees with the sentence 1.1 adds. Met: one entry under Changed, naming the rule,
      the two measurements it rests on and that `CONTRIBUTING.md` is unchanged.

## 2. Check

- [x] 2.1 Run `mise run check` on the commit that holds 1.1 and 1.2. Done when it passes. Met: commit
      `afdacaba`, 2026-12-15 11:21 CST, exit 0; nine gates, none failing, no gap.
