# Tasks

## 1. Rename the role

- [ ] 1.1 Rename the GitHub peer's role to `public_distribution` in `.ethos/release.toml` and
      record the change under `Unreleased` in the Changelog. Done when `.ethos/release.toml` names
      `public_distribution`, the Changelog entry has no Forge link, and `ethos lane format --check`
      and `ethos lane project --check` pass.

## 2. Check

- [ ] 2.1 Review the Change independently, read-only, and answer every finding in the artifacts.
      Done when the findings and their answers are recorded with the reviewer's report.
- [ ] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names.

## Workflow follow-up

- Archive the Change after the independent review and the repository's check pass.
- One full proof of the archive head, landing on `dev`, publication to each Forge, and the Lane's
  retirement.
