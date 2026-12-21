## Context

See [proposal.md](proposal.md). At `ce599f40`, `.ethos/release.toml` declares two publication
peers: `gitlab` with role `organization_collaboration`, and `github` with role
`independent_distribution`. The history rebuild DR-0006 records, as DR-0010 extends it, reads the
one peer whose role is `public_distribution` to resolve its public path; readiness of the draft
rebuild record on a scratch copy of `938985fa` (2026-12-21) refuses with
`rebuild_public_peer_unresolved` (`build/evidence/dr0024-rewrite-prep/readiness-1.json`). The ETHOS
design-build session replied on 2026-12-21 that the rename is this repository's own Change
(`build/evidence/dr0024-rewrite-prep/README.md`); the archived Change
`amend-the-rewrite-exception` leaves the rename to a separate Change
([its design](../archive/2026-12-21-amend-the-rewrite-exception/design.md#context)).

Searched the tracked tree at `ce599f40` for `independent_distribution` and `public_distribution`:
`.ethos/release.toml:15` is the only occurrence outside the archived Change
`amend-the-rewrite-exception`, whose design and proposal name the values; those are history and
stay as written.

## Goals / Non-Goals

**Goals:**

- The rebuild resolves the GitHub peer as its public peer, so the authorizing rebuild record can
  bind once ETHOS's marker rule and its released rebuild apply are in place.

**Non-Goals:**

- Running the rewrite or writing the rebuild record.
- Changing the GitLab peer's role, the publication rules, or any requirement of a specification.

## Decisions

### D1. Rename the role value in place

`.ethos/release.toml` keeps its structure; only the `github` peer's `role` value changes from
`independent_distribution` to `public_distribution`. The field is a free string that the rebuild
reads, and no check in the repository enumerates its values.

### D2. No specification changes

No requirement in `openspec/specs` names the peer role, so this Change sets `skip_specs` in
`.openspec.yaml` and names it in its proposal and Changelog entry.

## Risks / Trade-offs

- [Another ETHOS operation reads `independent_distribution`] → the ETHOS design-build session
  names the rebuild as the reader of `public_distribution`; `ethos lane project --check` and
  `mise run check` run after the edit.

## Migration Plan

This Change lands on `dev` and is published to both Forges like any other. Rolling back is
reverting it.
