# Design

## Context

See `proposal.md`. The walk read each entry's label and description as the reader's question and
judged whether the linked section answers it.

## Goals / Non-Goals

**Goals:** every entry's description says only what its section holds, and every reader question the
walk found without a route gains one.

**Non-Goals:** changing any topic's text; a second list of reader questions beside the task map.

## Decisions

**D1. Trim the promise, then route the rest.** Where a description named more than its section
holds, the description keeps what the section says and a sub-entry links the section that holds the
rest, rather than moving the main link to a broader page.

**D2. One entry, one question.** "Assess a period or a promotion" becomes two entries, since the
assessment section does not cover promotion and does not link to it.

**D3. New routes follow the pages' own "When to use".** The grow page names setting what a grade
expects, deciding a promotion and setting a hiring bar; communicate and human–AI collaboration have
sections for a decision document, a meeting, review before sending, and stop and handoff. Each gets
the shortest route that reaches its section.

**D4. Descriptions stay short.** A description names what its section holds in a task phrase; it
does not repeat the section's conditions (for example promotion's periods and evidence), which the
section itself states. The review's request to add them was declined.

## Risks / Trade-offs

- [A longer map] → seven sub-entries and three entries; every new line is one link with a short
  description.

## Migration Plan

None. Rollback: revert the Change.
