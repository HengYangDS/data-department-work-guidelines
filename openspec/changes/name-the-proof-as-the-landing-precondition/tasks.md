## 1. State the rule

- [ ] 1.1 Add the rule under `rules.tasks` in `openspec/config.yaml`: the full proof is a landing
      precondition, not a task; a Change's tasks end at the independent review and the repository's
      own check. Done when the block reads the new sentence and its other rules are unchanged.
- [ ] 1.2 Record the rule in `CHANGELOG.md` under Changed. Done when the entry names no convention
      version and agrees with the sentence 1.1 adds.

## 2. Check

- [ ] 2.1 Run `mise run check` on the commit that holds 1.1 and 1.2. Done when it passes.
