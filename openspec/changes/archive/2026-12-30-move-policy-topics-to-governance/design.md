# Design

## Context

See `proposal.md` — Why. Installed ETHOS `docs-registry.md` declares the first-level directories of
a documentation home as role homes and maps `role: policy` to `governance`; the eight topics all
declare `role: policy`. The governing change is `openspec/specs/publication/spec.md` and
`openspec/specs/guidance-discovery/spec.md`.

## Goals / Non-Goals

**Goals:**

- The eight policy topics live under `docs/governance/`, reachable from the task map and from a
  directory README, with every in-tree link and the profile declaration updated in one Change.

**Non-Goals:**

- Rewriting the topics' text, headings or anchors; that is the later writing pass.
- Adding a local check for the role homes, README or `normative_sources` parity; the product owns
  those checks.

## Decisions

### 1. One policy home, task map unchanged

All eight topics move together, so their sibling links (`deliver.md#...`) keep resolving.
`docs/README.md` stays the task map (the one route inventory) and links to `governance/<topic>.md`.

### 2. Governance README is a directory entry, not a second route map

`docs/governance/README.md` declares `role: index`, states its purpose and names the topics by
subject only. The split: the task map routes by work question and owns the route inventory; the
home README satisfies the docs-registry rule that a directory with two or more navigable children
has a README with a local route into its content.

### 3. No pointer pages at old paths; amend the publication scenario

The installed docs registry requires current surfaces to carry no redirect or locator page, while
the publication scenario kept an old heading with a pointer line. The scenario is rewritten: the
old path keeps no pointer page, incoming links change in the same Change, and the Changelog lists
the moved paths and anchors. The move alone stays a minor increment. A citation names a signed
release tag, so readers of an earlier edition still reach the page at that tag.

### 4. Same-Change maintenance duties

`normative_sources` in `.ethos/profile.toml` is updated here and CONTRIBUTING states the duty for
future policy-page changes; the product's one-directional check stays a product request. The
task-route walk review gains an owner in the review guide.

## Risks / Trade-offs

- An external project that links a current-tree path such as `docs/charter.md#...` breaks until
  it follows the moved link → the versioned route (`tag:docs/charter.md`) is unaffected, and the
  Changelog names the new path.
- `docs/governance/README.md` could be read as a second topic inventory → its text limits it to
  subject names and the task map stays the route owner.
