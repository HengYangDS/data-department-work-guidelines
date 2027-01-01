## 1. State the single-peer retirement

- [ ] 1.1 Add the `--peer PEER` sentence to the Retire the proposal ref section of
      `docs/guides/land-and-publish.md` and record it under `Unreleased` in `CHANGELOG.md`;
      done when the section says one peer can be retired alone and the Changelog names the
      Change.

## 2. Check

- [ ] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
