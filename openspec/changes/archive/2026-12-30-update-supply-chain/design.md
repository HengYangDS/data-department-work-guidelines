# Design

## Context

See `proposal.md` — Why. The verification template installed with ETHOS 0.3.0-beta.3
(`resources/.config/ci/verification.cue`) instantiates the GitHub workflow from
`verification.toml`. Its action pins (`actions/checkout`, `jdx/mise-action`, `actions/upload-artifact`)
are fixed in the template; only `supply.mise_version` is a repository parameter.

## Goals / Non-Goals

**Goals:**

- `.config/ci/verification.toml` and the generated workflow name Mise 2026.12.21.

**Non-Goals:**

- Editing the generated workflow's action pins by hand; they belong to the ETHOS model.
- Updating the locked ETHOS release itself; 0.3.0-beta.3 is the latest tag.

## Decisions

### 1. Take jdx/mise v2026.12.21

It is the newest stable jdx/mise release (published 2026-12-28T11:33:57Z, past the declared
24-hour cooldown on 2026-12-30).

### 2. Ask ETHOS to move the mise-action pin

`ethos lane project --check` refuses a workflow that differs from the template, so the pin
v5.8.0 (`52c224d3`, published 2026-12-28T20:30:48Z) is a product change delivered by the next
ETHOS release.

## Risks / Trade-offs

- A newer Mise could change behaviour the workflow relies on → the branch checks run on the
  Change's hosted runs.
