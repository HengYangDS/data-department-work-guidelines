## Context

`.config/mise/config.toml` declares `github:HengYangDS/ethos` at 0.2.0 as the repository's only
mise tool; ETHOS supplies its own Node and native checks. `.config/mise/mise.lock` locks the
ETHOS archives for linux-arm64, linux-x64 and macos-arm64 with provenance.

## Goals / Non-Goals

**Goals:**

- The pin names 0.3.0-beta.1 and the lock holds its three archives.
- `openspec/config.yaml` carries the new shared design rule on derived measures.

**Non-Goals:**

- Changing any document, gate or profile section.
- Changing the generated pipelines: their action pins come from the ETHOS model.

## Decisions

### 1. One Change for the pin and the shared rule

R-68 moves the pin at once; the shared rule is adopted in the same repository Change so each
repository sees one landing. The pin is one line in the mise configuration plus the lockfile
that native `mise lock` regenerates.

### 2. The shared rule arrives through repair-paradigm

`ethos lane repair-paradigm --apply` writes the paradigm's common design rules into
`openspec/config.yaml` and keeps the repository's own rules; no rule text is copied by hand.

### 3. The runtime rebinds through the product's activation route

`ethos hook install --runtime <0.3.0-beta.1 runtime> --reason …` selects the 0.3.0-beta.1
runtime and records the rollback digest.

## Risks / Trade-offs

- A new release can change behaviour the gates rely on -> the Change lands only after
  `mise run check`, readiness and the full proof pass on the lane head.
