# Design

## Context

See `proposal.md`.

## Goals / Non-Goals

**Goals:** no Forge is called delivered before the run of the ref just published there has ended.

**Non-Goals:** a wait script in the repository; changing ETHOS (request 15).

## Decisions

**D1. Find the ref's own run with the Forge's CLI.** `gh run list --branch BRANCH --commit OID` and
`glab ci list --ref BRANCH --sha OID` list one ref's runs at one commit (both checked on 2026-12-03
at `7ca9063d`: GitHub run 46964192778 on `dev`, GitLab pipeline 20378 on `dev`). Both take the
branch's short name and the full commit OID; an abbreviated OID lists nothing. A run is listed some
time after its push, so the guide says to look again. The guide names them, since the observation
cannot select a ref.

**D2. The observation stays the verdict.** Once the ref's run has ended, the observation's state
for that Forge decides, as before. The old "read again while a run is still going" stays as "if
it reads `running`, read it again once that run ends", since another run at the head can still be
going; a run cancelled with no runner is still rerun once.

## Risks / Trade-offs

- [Two commands where one should do] → kept until ETHOS observes by ref; the proposal names the
  sentence that then goes.

## Migration Plan

None. Rollback: revert the Change.
