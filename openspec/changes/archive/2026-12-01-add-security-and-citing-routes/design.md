# Design

## Context

See proposal.md for why. Read at DDWG `b18a2f5b` with installed ETHOS 0.2.0-beta.12. The installed
root catalogue admits `SECURITY.md` among the root entry documents and does not list
`CITATION.cff` (`contracts/paradigm/paradigm.toml`, `[root] entry_documents`). ETHOS's own
`SECURITY.md` gives the form followed here: the route, examples of what to report, documented
limits, and how a fix ships. GitHub's private vulnerability reporting read `enabled: true` and its
Issues `has_issues: false` at 2026-12-01 23:47:53 (`gh api`), after the repository owner's
decision.

## Goals / Non-Goals

**Goals:** from the README, a reporter reaches the private route and a reader who cites an edition
reaches what identifies it, each in one step; each fact keeps one owner.

**Non-Goals:** a contact address in source; restating a member's security duties; a citation file
before ETHOS admits it.

## Decisions

### D1. One private route, on the Forge outsiders can reach

Anyone reports through GitHub's **Report a vulnerability**; members may tell the department head
instead. GitLab is internal, so an outside reader cannot reach it. An email address was rejected:
it would put a personal contact in a public file and add a channel that no Forge setting governs.

### D2. Examples, not duties

`SECURITY.md` says what to report by example and links the charter's order of authority, where
security requirements come first, instead of stating a member's duty (DR-0007). Its limits repeat
no rule: the README already separates publication from actual use, and DR-0006 owns the one
history rewrite.

### D3. The tag names the edition

The README sends a reader who cites an edition to its signed release tag. It links the charter's
stewardship paragraph, which owns the sentence that exact released content is the signed tag's,
and DR-0006, whose rewrite changes commit IDs and keeps tag names; so a commit ID is not offered.
`CITATION.cff` waits until ETHOS admits it.

### D4. The audit's findings

The medium finding is answered by dropping the sentence on the checks page that stated the
internal GitLab's transport as a fact; the rule to observe each credential path stays, still bounded
to an isolated network. Traces remain: the specification scenario on registration tunnels, the
`http://` scheme of two decision records' placeholder links and the checks page's tunnel sentence.
Read together they still suggest the transport. Removing them needs a specification delta and
edits to decision records, which the later Change that shrinks the specifications and retires the
governance pages makes in one place; this Change does not. The low findings stay as
`build/evidence/b2-public-surface/audit.md` lists them, each with its reason.

## Risks / Trade-offs

- [GitHub's settings live outside the source and can be changed without a commit] → the README
  and `SECURITY.md` name the route; ETHOS request 9 asks for Forge settings declared by peer role.
  Until then a change to them is the repository owner's decision, read back after it is made.
- [No response time is promised] → `SECURITY.md` says so, as ETHOS's does.
