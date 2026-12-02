# Tasks

## 1. Contributing

- [x] 1.1 "Prove and land" reads a Forge's runs with `ethos publish --observe-hosted --json` and
      says to rerun once a GitHub run that no runner took (design D1, D2)
- [x] 1.2 Step 3 of "Publish a release" reads the selected peer's state the same way (D1)

## 2. Record and verify

- [x] 2.1 Add an entry under `Unreleased` in `CHANGELOG.md`
- [x] 2.2 `mise run check` and `openspec validate observe-hosted-runs-with-ethos --strict` pass on
      the lane
