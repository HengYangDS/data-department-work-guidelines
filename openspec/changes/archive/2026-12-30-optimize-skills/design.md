# Design

## Context

See `proposal.md` — Why. Installed ETHOS caps the description at 60 words, requires the sections
`When to Use`, `Workflow`, `Evidence` and `Trust Boundary`, and includes only the files named in
`package.toml`; it checks the package digest. `guidance-discovery/spec.md` says the Skill states no
rule and carries no copy of the guidance.

## Goals / Non-Goals

**Goals:**

- The Skill's description names work categories, not a second copy of the route inventory.
- Procedure that does not fit the description lives one level deep in `references/`.

**Non-Goals:**

- Adding a route crosswalk or a second inventory; the task map owns routes.
- Changing any rule or publishing to the host library; the owner confirms `--force` separately.

## Decisions

### 1. Categories, not routes

The description and "When to Use" name work categories; the task map stays the only route
inventory, so a route change needs no Skill edit and no mirror check.

### 2. One procedure reference

`references/reading-a-release.md` holds the tag ladder, fallbacks, stop rule and worked example; it
states procedure only. `package.toml` includes it, and the digest covers both files.

### 3. The README states the working commands

`set-source` takes the tree URL and the library entry; the digest comes from the single-gate
command, since `mise run check` bounds its output.

## Risks / Trade-offs

- A host holds an older deployed copy until `set-source --force` → the README names the step and
  the owner approves the force; the source change is inert otherwise.
