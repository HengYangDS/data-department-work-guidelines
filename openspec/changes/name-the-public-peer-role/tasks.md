# Tasks

## 1. Rename the role

- [x] 1.1 Rename the GitHub peer's role to `public_distribution` in `.ethos/release.toml` and
      record the change under `Unreleased` in the Changelog. Done when `.ethos/release.toml` names
      `public_distribution`, the Changelog entry has no Forge link, and `ethos lane format --check`
      and `ethos lane project --check` pass. Met 2026-12-21: `602acb20` changes both files;
      format (`role-format-check-1.json`) and project (`role-project-check-1.json`) pass.

## 2. Check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in the artifacts.
      Done when the findings and their answers are recorded with the reviewer's report. Met
      2026-12-21: a fresh read-only reviewer of `70ec3135..c8334fd4` found 2 Must, 2 Should and 3
      Nits; all are fixed in `e2085682` (`build/evidence/dr0024-rewrite-prep/review-2.md`).
- [x] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-21: `mise run check` on
      `b581862b` passed format, project and the host proof (`pass observed`, 9 gates, no
      Attestation) under host ticket `01797860300216651000-88776-df8e3ad698c8b663.json`
      (queued 21:38:21, admitted 21:44:35, released exit 0 at 21:44:51;
      `role-check-ticket-1.out`, `role-ticket-1-check.log`).

## Workflow follow-up

- Archive the Change after the independent review and the repository's check pass.
- One full proof of the archive head, landing on `dev`, publication to each Forge, and the Lane's
  retirement.
