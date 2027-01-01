---
subject: data-department-work-guidelines:platform-requests
role: reference
state: canonical
relations: {}
---

# ETHOS requests and interim holds

Purpose: one view of what this repository has asked ETHOS for, which local copy or workaround
waits on it, what to remove when ETHOS ships the capability, and the local interim holds that
wait on no ETHOS request. ETHOS's own team plan is the
statement of record; this page keeps only the fields this repository acts on.

| Request                                                             | ETHOS state         | Local hold now                                                                    | Exit                                                                                                                                         |
| ------------------------------------------------------------------- | ------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Restated-rule report (Request 21)                                   | admitted 2026-12-29 | none; the review re-audits by hand                                                | when the report ships, retire the manual duplicate audit                                                                                     |
| Decisions index from record front matter (Request 22)               | admitted 2026-12-29 | `docs/decisions/README.md` status and date columns stay hand-aligned              | when the generator or check ships, drop the manual alignment                                                                                 |
| The CI model's `jdx/mise-action` pin to v5.8.0 (Request 23)         | answered 2026-12-31 | `ethos lane project` keeps the model's v5.7.0 pin in `.github/workflows/ci.yml`   | ETHOS ships the model's v5.8.0 pin; regenerate CI and drop this row                                                                          |
| `normative_sources` compared with `role: policy` pages (Request 24) | answered 2026-12-31 | `.ethos/profile.toml` list kept by hand                                           | when the check ships, keep only the one-line contributor duty                                                                                |
| `skills` gate digest computed from `include` files (Request 25)     | answered 2026-12-31 | `.agents/skills/data-department-work/package.toml` `expected_digest` kept by hand | when ETHOS ships, delete the field, the README digest step and its pointer in `CONTRIBUTING.md`; do not delete the field before that release |
| Task-map routes compared with Skill triggers (Request 26)           | answered 2026-12-31 | the task map's routes and the Skills' triggers are compared by hand               | when the check ships, set `route_source` and `routes` in `activation.toml` and drop the manual comparison                                    |
| Exact rerun command for a GitHub run no runner took (Request 27)    | answered 2026-12-31 | a GitHub run cancelled with no steps is rerun by hand with `gh run rerun RUN_ID`  | when the observation's `next_action` carries the command, drop the manual rerun                                                              |

## Interim holds without a request

These local holds wait on no ETHOS request.

| Hold                                         | Where it lives                     | Exit                                                                                | Checked                                  |
| -------------------------------------------- | ---------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------- |
| Spelling increment on the shared prose check | `.config/checks/vale/vale.ini`     | when the shared spelling check qualifies this corpus and vocabulary                 | at each review cycle                     |
| `skills` gate listed in both proof sets      | `system/gates.toml` `[proof_sets]` | when installed ETHOS's full graph selects the `skills` gate for `.agents/skills/**` | at each move of the locked ETHOS release |

Closed requests leave this page on the release that carries the fix. A request this page does not
name may still be open; the untracked request log remains the fuller record.
