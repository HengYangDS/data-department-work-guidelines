# Tasks

## 1. Widen the check

- [x] 1.1 Make the `check` task in `.config/mise/config.toml` run the formatter's check, the
      generated-CI check and `ethos prove --host --execute --json`, in that order; done when
      `mise run check` passes on the lane head and reports nine gates.
- [x] 1.2 Show in a throwaway clone that `check` refuses a plain YAML scalar with `: ` in
      `openspec/config.yaml`, a second `### Changed` in the Changelog and a Skill description over
      60 words; done when each run exits non-zero and names its gate
      (`build/evidence/check-runs-every-gate/trials/`).

## 2. Documentation

- [x] 2.1 Make the route for an uncommitted edit in Contributing, its command table and the
      configuration page say what `check` runs and that it takes no paths; done when no tracked
      text says that paths limit `check`.
- [x] 2.2 Add the Changelog entry under `Unreleased`; done when it names the widened `check` and
      the dropped path use.

## 3. Verification

- [x] 3.1 Run the nine gates one by one on the final commit; done when all pass.
