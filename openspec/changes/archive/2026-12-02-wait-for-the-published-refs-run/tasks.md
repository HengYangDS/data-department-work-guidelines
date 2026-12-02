# Tasks

## 1. Contributing

- [x] 1.1 "Prove and land" finds and follows the published ref's own run before the observation's
      `passed` counts (design D1, D2)
- [x] 1.2 Step 3 of "Publish a release" does the same for each published branch (D1)

## 2. Record and verify

- [x] 2.1 Add an entry under `Unreleased` in `CHANGELOG.md`
- [x] 2.2 `mise run check` and `openspec validate wait-for-the-published-refs-run --strict` pass on
      the lane
