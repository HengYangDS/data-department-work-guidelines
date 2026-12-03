# Tasks

## 1. Apply the decision

- [x] 1.1 In `openspec/config.yaml`, add to the proposal rule the sentence "Judge each against the
      text it replaces and every rule on the same act, and name other rules either completely or as
      examples." before "The topic is the duty's only statement (DR-0007)." (Decisions 1 to 3)

## 2. Record and verify

- [x] 2.1 Add one `Changed` entry under `Unreleased` in `CHANGELOG.md`
- [x] 2.2 `openspec instructions proposal --change judge-duties-against-every-rule` shows the added
      sentence among its rules
- [ ] 2.3 `mise run check` and `openspec validate judge-duties-against-every-rule --strict` pass on the
      committed head
