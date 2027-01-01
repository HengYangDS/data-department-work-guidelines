# Design

## Context

See `proposal.md` — Why. The 2026-12-31 and 2027-01-01 sessions left two GitHub proposal refs
not retired because `ethos publish --retire --ref … --probe-remote` reads every declared peer
and GitLab is unreachable off the intranet. `ethos publish --help` lists `--peer PEER`
("Publish only to this declared peer, not to every peer"), and the retire probe with
`--peer github` returned a `next` command that keeps `--peer github` and reports a gap only
for GitHub.

## Goals / Non-Goals

**Goals:**

- The retire section says a peer can be retired alone with `--peer PEER`, and that another
  peer's unreadable answer holds only its own retirement.

**Non-Goals:**

- Changing how `ethos publish --observe-hosted` reports peers: it already reports each peer's
  state separately.
- Changing ETHOS.

## Decisions

### 1. One sentence in the retire section

The section already tells the maintainer to run the preview and retry a preview that could not
read a peer. The addition names the flag that limits the preview and its apply to one peer,
and what remains owed for the others.

## Risks / Trade-offs

- A peer skipped this way keeps a proposal ref until it is retired later; the sentence says
  the retirement stays owed.
