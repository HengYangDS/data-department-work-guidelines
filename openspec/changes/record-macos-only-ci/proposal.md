# Proposal: record-macos-only-ci

## Why

On 2026-11-25 the department head chose that CI runs only on ARM macOS (commit `3a1c5618`),
and `.config/ci/verification.toml` restates that choice in a comment. The reason, the
alternatives and the condition for revisiting it are recorded nowhere the repository keeps
across Changes. The locked Mise configuration still pins ETHOS archives for `linux-arm64` and
`linux-x64` (`.config/mise/mise.lock`), which no CI job installs: the attestation of the two
Linux entries is verified only when a Linux install runs. The archived Change
`2026-12-16-ethos-github-pin` recorded that limit as unproved, and a 2026-12-17 review flagged
the missing Linux CI leg. The [decision register](../../../docs/decisions/README.md) is where a
lasting choice keeps its reason, so the choice enters there.

## What Changes

- New decision record `docs/decisions/dr-0009-ci-runs-only-on-macos.md` states the choice that
  CI runs only on ARM macOS on both Forges, the alternatives rejected (GitHub Linux legs; a
  GitLab Linux runner), what it means for the Linux lock entries, and when to revisit it.
- `docs/decisions/README.md` lists DR-0009 in its table.
- `CHANGELOG.md` records the record under `Unreleased`.
- No other tracked file changes: CI parameters, generated CI files, the lock and the
  specifications stay as they are.

## Capabilities

### New Capabilities

None. No specification is introduced (`skip_specs: true`).

### Modified Capabilities

None. `openspec/specs` was searched on 2026-12-18: `guidance-discovery` (six requirements),
`publication` (four) and `verification` (two) hold the repository's stored requirements.
`verification`'s "Verification is installed ETHOS's full proof" asks the full host graph to
verify each pushed head on each Forge, which the macOS job on each Forge does; the record
states a choice and its limits without contradicting or narrowing any requirement.

## Work duties

None. No rule on the same act changes: the Change adds a decision record and its index row,
and adds, alters or removes no duty of members and Agents.

## Impact

A reader of the decision register can find why CI runs only on macOS and what is unproved about
the Linux lock entries. Every changed file is documentation.
