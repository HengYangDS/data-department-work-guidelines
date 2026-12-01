# Proposal

## Why

DDWG is public on GitHub, but nothing tells an outside reader how to report a security or privacy
problem in it, or what identifies an edition when citing it. Until 2026-12-01 GitHub's private
vulnerability reporting was off and Issues were on, so the only visible route was a public issue,
which would repeat a leak it reports (`gh api`, read 2026-12-01 23:34; public-surface report of the
2026-12-01 committee, `build/evidence/expert-committee-20261201-repo/public-surface.md`). The
README gives no route for citing an edition, and DR-0006's rewrite will change commit IDs while
keeping tag names. The audit of the public text for this change found one deployment detail that
should not be public (`build/evidence/b2-public-surface/audit.md`).

## What Changes

- Add `SECURITY.md` at the root: report privately through GitHub's **Report a vulnerability**, or,
  for members, to the department head; what to report; the documented limits; how a fix ships.
  On the repository owner's decision of 2026-12-01, GitHub's private reporting is on and its
  Issues are off.
- README gains two short routes: name the signed release tag to use or cite an exact edition, and
  report security problems through `SECURITY.md`.
- The checks page drops the sentence that stated the internal GitLab's transport as a fact about
  this deployment, and keeps the rule about observing each credential path, bounded to an isolated
  network.
- Changelog entries under `Unreleased`.

Work duties of members and Agents: none is added, altered or removed. `SECURITY.md` describes a
route open to anyone; members' duties on security stay in the charter's "Two Kinds of Authority"
(`docs/charter.md`), which `SECURITY.md` links and does not restate.

Specifications: `openspec/specs` was searched for entries, security, reporting, citation, tags,
Forge roles and the runner transport. guidance-discovery "Task-oriented guidance discovery" asks
for one concise human entry that links the task map without repeating its inventory; two routes
that point elsewhere keep it. repository-governance "Published history changes only by the recorded
decision" already promises that tag names survive the rewrite, which is what the README tells
readers who cite an edition to rely on. publication "Release identity binds VERSION, the
Changelog, and the signed tag" defines the tag the README names. publication "Per-Forge runner
isolation protects source verification" states its transport scenario as a condition, not as a
description of this deployment, and is left unchanged. None is contradicted or narrowed, so
`skip_specs` is set.

Out of scope: `CITATION.cff`, which installed ETHOS's root catalogue does not admit yet and which
DDWG has asked ETHOS to admit; the licence, which waits for the department head's decision; Forge
description and topics; the archived Changes' wording; the traces of the same transport that
remain in a specification scenario, two decision records' placeholder links and the checks page's
tunnel sentence, which a later Change that retires the governance pages and shrinks the
specifications takes up.

On its own this change would make a minor edition: a new public route.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

`SECURITY.md` (new), `README.md`, `docs/governance/checks-and-ci.md` and `CHANGELOG.md`. GitHub's
settings changed outside the source, by the repository owner's decision.
