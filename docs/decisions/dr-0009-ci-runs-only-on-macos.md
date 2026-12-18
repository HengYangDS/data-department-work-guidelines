---
subject: data-department-work-guidelines:decision:ci-runs-only-on-macos
role: decision
state: canonical
decision_id: DR-0009
decision_status: accepted
date: 2026-11-25
relations:
  current_owner: ../../.config/ci/verification.toml
---

# DR-0009: CI Runs Only on macOS

## Context

On 2026-11-25 the department head chose that CI runs only on ARM macOS: GitHub on the hosted
`macos-latest` runner and GitLab on the project-locked macOS guest's runners, both selected by
the one label `macos-latest` (commit `3a1c5618`). The same choice removed the Linux and Windows
jobs, the Linux container image and the package-registry Mise download. The comment above
`[github]` in `.config/ci/verification.toml` states the choice and attributes it to the
department head on that day.

The locked Mise configuration pins the ETHOS archive for three platforms, `linux-arm64`,
`linux-x64` and `macos-arm64` (`.config/mise/mise.lock`, `lockfile_platforms` in
`.config/mise/config.toml`), and an install checks the archive against the release's GitHub
attestation (`locked_verify_provenance`). No CI job installs Linux, so the attestation of the two
Linux entries is verified only when a Linux install runs. The archived design of
`2026-12-16-ethos-github-pin` records that limit as unproved, and a review of the generated CI
files on 2026-12-17 flagged the missing Linux CI leg.

## Decision

CI runs only on ARM macOS, on both Forges. No CI job runs on Linux. The Linux lock entries stay
in `mise.lock` for installs on Linux; their attestation is verified at install time by
`mise install --locked`, not by CI.

## Alternatives Rejected

- Adding GitHub Linux legs (`ubuntu-24.04`, `ubuntu-24.04-arm`) to `[github] runners` in
  `.config/ci/verification.toml`: GitHub's hosted Linux runners are free for this public
  repository, but the two Forges would then verify different platforms, branch protection would
  not require the new checks, and the host proof would run on Linux, where it has never run.
  The department head cut the Linux jobs on 2026-11-25.
- Adding a GitLab Linux runner: the GitLab runners live on the project-locked macOS guest, and a
  Linux runner would be another host to admit and isolate.

## Consequences and Boundary

[Verification is installed ETHOS's full proof](../../openspec/specs/verification/spec.md) asks the
full host graph to verify the head that lands and each pushed head on each Forge; the macOS job
on each Forge does that. A Linux-only failure in a lock entry or in the host proof stays unseen
until someone installs on Linux.

Current behavior stays with its owners: `.config/ci/verification.toml` declares the runners both
Forges select, and `.config/mise/config.toml` with `mise.lock` owns the locked supply and its
platforms. This record states the choice and its reason; it changes no file of either.

## Evidence and Revisit

The department head decided on 2026-11-25; commit `3a1c5618` on that day carries the change, and
the comment in `.config/ci/verification.toml` records the decision and its author. The record was
written on 2026-12-18 from `mise.lock` (three platform entries), `.config/mise/config.toml`
(`lockfile_platforms`, `locked_verify_provenance`), the archived design of
`2026-12-16-ethos-github-pin`, and the GitHub API's report that the repository is public.

Revisit when a contributor installs on Linux as a supported platform, when a Linux-only failure
is reported, or when either Forge admits a Linux runner. A new choice supersedes this record.
