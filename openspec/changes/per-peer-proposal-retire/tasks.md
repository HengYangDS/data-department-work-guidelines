## 1. State the single-peer retirement

- [x] 1.1 Add the `--peer PEER` sentence to the Retire the proposal ref section of
      `docs/guides/land-and-publish.md` and record it under `Unreleased` in `CHANGELOG.md`;
      done when the section says one peer can be retired alone and the Changelog names the
      Change. Met 2027-01-01 (content ee272a6a; design reworded in 1dd01ab4).

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-01:
      `mise run check` exit 0 on 1dd01ab4.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
