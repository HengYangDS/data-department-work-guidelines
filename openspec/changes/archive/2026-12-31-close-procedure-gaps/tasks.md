## 1. State the preconditions

- [x] 1.1 State the GitHub protected-branch precondition in `docs/guides/publish-a-release.md`
      step 3; done when the step says a commit with no successful required-check run is refused
      and names the proposal-ref route. Met 2026-12-31 (content 42b88432).
- [x] 1.2 State the pre-archive relative link depth in `openspec/config.yaml`; done when the
      proposal rules say a Change's own links resolve from `openspec/changes/<id>/` and give
      `../../../` to the repository root. Met 2026-12-31 (content 42b88432).
- [x] 1.3 State the retry on an unreadable Forge answer in `docs/guides/land-and-publish.md`
      steps 4 and 5; done when both steps say to repeat the read, and `CHANGELOG.md` records the
      change under `Unreleased`. Met 2026-12-31 (content 42b88432).

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head. Met 2026-12-31:
      `mise run check` exit 0 on the evidence head; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
