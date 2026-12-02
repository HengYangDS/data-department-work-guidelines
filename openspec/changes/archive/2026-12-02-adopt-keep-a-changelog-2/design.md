# Design

## Context

See `proposal.md`. The preamble is the only place that states which Keep a Changelog version the
file follows; released entries are not touched.

## Goals / Non-Goals

**Goals:** the Changelog names the Keep a Changelog version the department head chose.

**Non-Goals:** adopting 2.0.0's new guidance, or rewriting any entry.

## Decisions

**D1. Move the version, not the entries.** 2.0.0 keeps the format, so no existing entry needs
rewriting. Its new guidance (for example marking breaking changes) is not adopted here; a later
Change may take it up.

**D2. Adopt before the upstream tag, as the department head decided.** The 2.0.0 page and its
dated changelog entry exist, while the site's version switcher and the upstream tags do not list it
yet. The premise is the department head's decision, relayed by the ETHOS session, not a claim that
2.0.0 is released.

## Risks / Trade-offs

- [2.0.0 changes before it is tagged] → only the link's target would move; the format it states is
  the one this file already follows.

## Migration Plan

None. Rollback: revert the Change.
