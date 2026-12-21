# Tasks

## 1. Land the record

- [ ] 1.1 Write `rebuild.toml` and this Change's artifacts. Done when the record's base is
      `ea72b3fcbdcf207b1bf8a3993ccea00f4d9636fb`, its three entries carry the counts 73, 8,762
      and 3 that `readiness-4.json` reports, its refs match `git for-each-ref` (outside the
      Lane's `work/` branch) and `git ls-remote` heads and tags on both Forges, and
      `ethos lane format --check` and `ethos lane project --check` pass.

## 2. Check

- [ ] 2.1 Review the Change independently, read-only, and answer every finding in the artifacts.
      Done when the findings and their answers are recorded with the reviewer's report.
- [ ] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names.

## Workflow follow-up

- One full proof of the lane head (landing precondition), landing on `dev`, publication to each
  Forge's `dev`, and the Lane's retirement. The Change is not archived: it stays active until the
  rewrite applies, because the record's binding requires `base..old` to touch only this Change.
- After ETHOS applies the rewrite: archive this Change, land the commit map, record the recreated
  tags' CI and the pins in other repositories, and add the Changelog entry.
