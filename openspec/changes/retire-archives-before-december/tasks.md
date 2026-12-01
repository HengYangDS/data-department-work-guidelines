# Tasks

## 1. Retire the copies

- [ ] 1.1 Remove the 81 archived Changes dated before 2026-12-01; done when only
      `2026-12-01-allow-the-decided-history-rewrite` remains under `openspec/changes/archive/`.
- [ ] 1.2 Rebind DR-0005's evidence section to the three `tasks.md` files at the full commit of
      `v10.3.0` and name the open reader-route review; the docs-registry and markdown-links gates
      pass.
- [ ] 1.3 Add a `Removed` entry under `Unreleased` in `CHANGELOG.md`; `mise run check` passes.

## 2. Verification

- [ ] 2.1 `openspec validate retire-archives-before-december --strict` passes, and the fast gates
      pass on the final commit.
