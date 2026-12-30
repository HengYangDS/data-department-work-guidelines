# Design

## Context

See `proposal.md` — Why. The publication requirement says a citation names a signed release tag;
the release guide ended at the Forge read-back. The diagnosis evidence and the runbook name the
consumers and the request log.

## Goals / Non-Goals

**Goals:**

- A release step reaches each known consumer and the installed Skill.
- One tracked view of what waits on ETHOS and what to remove when it ships.
- Evidence is written where the record reads it.

**Non-Goals:**

- Reading the consumer projects' rules here; each project's own file stays the authority.
- Sending the two new ETHOS requests; the register names them as not sent.

## Decisions

### 1. The register names where, not what

`consumers.md` lists the project, where its pin lives, the last observation and who updates it. A
row is an observation; the release reads the project before changing it. Only projects whose rules
are shown to cite a tag are added.

### 2. The request register keeps only fields DDWG acts on

Request, ETHOS state, local hold and exit. ETHOS's plan remains the record; the untracked request
log remains the fuller history.

### 3. The release and evidence steps live in one guide each

Consumer and Skill propagation goes in `publish-a-release.md` step 5, where the release ends;
evidence placement goes in `land-and-publish.md` step 1, where a Change starts. No second
procedure is created.

## Risks / Trade-offs

- A consumer row goes stale → the page says the value is the last observation and the release
  re-reads the project.
- The register could be read as authority for a pin → each project's own rules stay the
  authority, stated on the page.
