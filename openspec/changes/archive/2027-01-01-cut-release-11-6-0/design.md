# Design

## Context

See `proposal.md` — Why. The department head's words on 2027-01-01 17:22: 「发 11.6.0」. The
11.5.0 edition used the same two-Change cut: one sets `VERSION`, the next moves `Unreleased`
under a dated heading.

## Goals / Non-Goals

**Goals:**

- `VERSION` reads `11.6.0` before the edition Change cuts the Changelog.

**Non-Goals:**

- Cutting the dated Changelog heading here; the archived edition Change does that.
- Moving the tag, the Release or the Skill library; they follow steps 3–5 of
  [publishing a release](../../../../docs/guides/publish-a-release.md).

## Decisions

### 1. Minor version

The four Changes since 11.5.0 edit procedures and registers only; no requirement, route or
command broke, so the minor increment fits SemVer.

### 2. GitHub first, GitLab when the peer answers

GitLab `192.168.64.101:18086` is unreachable from this Mac while the head is off the intranet.
The publication requirement says an unavailable unselected Forge does not block the selected
one, so the edition is published to GitHub alone now and the same commit and tag go to GitLab
when it answers.

## Risks / Trade-offs

- Until GitLab receives the commit and the tag, 11.6.0 exists on GitHub only; the delivery
  stays owed and is written into the memories and the runbook.
