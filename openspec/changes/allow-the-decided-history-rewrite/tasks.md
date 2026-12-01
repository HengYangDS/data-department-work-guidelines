# Tasks

## 1. Rules

- [x] 1.1 Add DR-0006 in `docs/decisions/` with its row in the register; the decision-record and
      docs-registry gates pass.
- [x] 1.2 Name the exception in `docs/governance/change-and-release.md` and in `CONTRIBUTING.md`'s
      "Publish a release", each linking to the requirement and DR-0006; markdown-lint, prose and
      markdown-links pass.
- [x] 1.3 Record the change under `Unreleased` in `CHANGELOG.md`, with the advice to clone again or
      reset after the rewrite; `mise run check` passes.

## 2. Verification

- [ ] 2.1 `openspec validate allow-the-decided-history-rewrite --strict` passes, and the fast
      gates pass on the final commit.

## Workflow follow-up

- After this Change lands on `dev`, tell the ETHOS repository work that the rules here now allow
  the rewrite.
- After the rewrite and before the next edition, a new Change tracks the old-to-new commit map,
  records the recreated tags' source jobs, and checks each recreated tag, `dev`, `main` and Release
  against "Published history changes only by the recorded decision".
