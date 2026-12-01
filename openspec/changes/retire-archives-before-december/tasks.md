# Tasks

## 1. Retire the copies

- [x] 1.1 Remove the 81 archived Changes dated before 2026-12-01; done when only
      `2026-12-01-allow-the-decided-history-rewrite` remains under `openspec/changes/archive/`.
- [x] 1.2 Rebind DR-0005's evidence section to the three `tasks.md` files at the full commit of
      `v10.3.0`; done when each linked path exists at that commit (`git cat-file -e`).
- [x] 1.3 Add a `Removed` entry under `Unreleased` in `CHANGELOG.md`; done when it names the
      Change's effect and where the copies remain.

## 2. Verification

- [ ] 2.1 `openspec validate retire-archives-before-december --strict` passes, and the fast gates
      pass on the final commit.
