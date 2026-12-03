# Tasks

## 1. Apply the decision

- [x] 1.1 In `openspec/config.yaml`, add to the proposal rule, before "The topic is the duty's only
      statement (DR-0007).", the sentence "Judge what happens to each against the text before the
      Change and every other rule on the same act in the charter and the topics; name all of those
      rules, or mark those named as examples." (Decisions 1 to 3)

## 2. Record and verify

- [x] 2.1 Extend the `Unreleased` entry for DR-0007 in `CHANGELOG.md` with what the rule now asks
      (Decision 4)
- [x] 2.2 `openspec instructions proposal --change judge-duties-against-every-rule` shows the added
      sentence among its rules
- [x] 2.3 `mise run check` and `openspec validate judge-duties-against-every-rule --strict` pass on
      the committed head
