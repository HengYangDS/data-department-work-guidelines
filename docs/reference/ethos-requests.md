---
subject: data-department-work-guidelines:platform-requests
role: reference
state: canonical
relations: {}
---

# ETHOS requests and interim holds

Purpose: one view of what this repository has asked ETHOS for, which local copy or workaround
waits on it, and what to remove when ETHOS ships the capability. ETHOS's own team plan is the
statement of record; this page keeps only the fields this repository acts on.

| Request                                                      | ETHOS state         | Local hold now                                                                  | Exit                                                          |
| ------------------------------------------------------------ | ------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Restated-rule report (Request 21)                            | admitted 2026-12-29 | none; the review re-audits by hand                                              | when the report ships, retire the manual duplicate audit      |
| Decisions index from record front matter (Request 22)        | admitted 2026-12-29 | `docs/decisions/README.md` status and date columns stay hand-aligned            | when the generator or check ships, drop the manual alignment  |
| The CI model's `jdx/mise-action` pin to v5.8.0               | not sent            | `ethos lane project` keeps the model's v5.7.0 pin in `.github/workflows/ci.yml` | ask ETHOS at the next rebind; no local edit                   |
| `normative_sources` compared with each page's `role: policy` | not sent            | `.ethos/profile.toml` list kept by hand                                         | when the check ships, keep only the one-line contributor duty |

Closed requests leave this page on the release that carries the fix. A request this page does not
name may still be open; the untracked request log remains the fuller record.
