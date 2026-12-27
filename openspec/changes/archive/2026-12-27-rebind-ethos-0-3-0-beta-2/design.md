## Context

`.config/mise/config.toml` declares `github:HengYangDS/ethos` at 0.3.0-beta.1 as the repository's
only mise tool; ETHOS supplies its own Node and native checks. `.config/mise/mise.lock` locks the
ETHOS archives for linux-arm64, linux-x64 and macos-arm64 with provenance. The release's pre-push
hook fix lets DR-0013 step 3 push the rewritten refs inside the publication push timeout.

## Goals / Non-Goals

**Goals:**

- The pin names 0.3.0-beta.2 and the lock holds its three archives.
- `ethos status --json` on 0.3.0-beta.2 reports no required gap.

**Non-Goals:**

- Changing any document, gate or profile section.
- Changing the generated pipelines: their action pins come from the ETHOS model.
- Running the DR-0013 publication; it follows the landing of this Change.

## Decisions

### 1. One Change for the pin

R-68 moves the pin at once. The pin is one line in the mise configuration plus the lockfile that
native `mise lock` regenerates.

### 2. The runtime rebinds through the product's activation route

`ethos hook install --runtime <0.3.0-beta.2 runtime> --reason …` selects the 0.3.0-beta.2
runtime and records the rollback digest.

## Risks / Trade-offs

- A new release can change behaviour the gates rely on -> the Change lands only after
  `mise run check`, readiness and the full proof pass on the lane head.
