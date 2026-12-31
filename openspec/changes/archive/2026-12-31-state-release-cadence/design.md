# Design

## Context

See `proposal.md` — Why. The owner's words on 2026-12-31 08:06: 「按照你认为最符合理想终态的最佳方式」
answered the four open items named in the 2026-12-31 retrospective. The reports behind them are in
`build/evidence/` (consumer sessions' replies, the ETHOS request log
`build/evidence/expert-committee-20261201-repo/ethos-requests.md`, runbook entry of 2026-12-31).

## Goals / Non-Goals

**Goals:**

- The release guide states when an edition is cut, so a session does not cut one by habit.
- Both register pages show what was observed or answered on 2026-12-31.

**Non-Goals:**

- Changing the two-Change edition itself; folding it into one waits on ETHOS.
- Reading the consumer projects' repositories here.

## Decisions

### 1. On-demand cadence

An edition is cut when the department head asks, or when a citing project needs a change that
only a signed release tag can carry. Changes land on `dev` between editions. A fixed weekly
interval would create editions with nothing a consumer needs; per-batch editions cost two
Changes, several hosted runs and a GitLab ticket each, as 11.3.0 and 11.4.0 both showed.

### 2. Remove ddwg-film from the consumer table

The page says to add a project only after its own rules are read and shown to cite a release
tag, and to remove a row when it stops. `ddwg-film`'s session reported that its manifest pins a
commit (`0e8b96e3…`) and per-file SHA-256 hashes, not a release tag; it therefore has no pin a
release moves. The sentence below the table records the fact so it is not lost.

### 3. Requests 23 and 24 as answered

ETHOS 纳管回流 forwarded both to ETHOS 底座研发, which answered on 2026-12-31: the model pin
moves to `jdx/mise-action` v5.8.0 (`52c224d3…`) with no supply parameter; `normative_sources`
gets a check reporting `normative_sources_mismatch:<path>`, not a generator. Both wait on ETHOS
统筹规划 scheduling them; the local holds stay as written.

## Risks / Trade-offs

- The cadence sentence names the department head; if another role ever asks for a release, the
  sentence needs widening.
- The consumer register is a snapshot; the next release re-asks.
