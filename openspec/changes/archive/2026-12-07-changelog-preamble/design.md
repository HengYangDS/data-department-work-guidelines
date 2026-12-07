# Design

## Context

ETHOS declares one changelog preamble sentence in its repository paradigm and reports
`changelog-preamble` when the opening of a governed changelog does not carry it. The check compares the
declared sentence as words, so a paraphrase in the repository's own voice does not satisfy it. The
obligation reports and does not block: the accepted requirement in `repository-paradigm` keeps a
changelog report-only, so rewording one is the repository's own act. See `proposal.md` for why.

## Goals / Non-Goals

**Goals:**

- The preamble carries the sentence ETHOS declares, so the report names no `changelog-preamble` gap.
- The repository's own statements about release states and branch editions stay in the preamble.
- The links stay unversioned.

**Non-Goals:**

- Changing the format version the repository follows. The paradigm owns it.
- Changing any entry, guideline or gate.
- Touching any other governed repository's preamble.

## Decisions

### 1. Put the declared sentence in place of the paraphrase

"All notable changes to the Data Department work guidelines are recorded here." stays. "This file
follows … and editions follow …" becomes the declared sentence, which says "versions" where the
repository said "editions" because the declared sentence is ETHOS's and is not reworded per
repository. The two following sentences about release states and branch editions stay as they are.

Alternative considered: keep "editions" and add the declared sentence. Rejected: two sentences
stating the same convention in different words, one of them not the declared one, leave a reader
wondering which binds, and the check would still report the paraphrase as no declared sentence.

### 2. Keep the links where they are

The preamble already links the unversioned sites, so replacing the sentence keeps those addresses.

### 3. Remove the unreleased entry that records the format switch

`[Unreleased]` holds one entry from an earlier edit: "This file now follows [Keep a Changelog
2.0.0](https://keepachangelog.com/en/2.0.0/) instead of 1.1.0. The format is unchanged, so no
existing entry needs rewriting." The owner's decision of 2 December 2026 says no entry records a
switch of format version, so the entry is removed rather than restated without the version: it says
nothing a reader of this file needs.

Alternative considered: keep the entry and drop the version from its link. Rejected because the
entry's only content is the switch it would then no longer name.

### 4. Leave released entries as written

`preamble_errors` reads the opening alone. Released entries are history and stay as written.

## Risks / Trade-offs

- A wrong word in the sentence keeps the gap → the paradigm repair names the sentence ETHOS
  declares, so the next edit copies it from there.
- The repository's word "editions" leaves the convention sentence → it stays in the sentence about
  branch editions and in "editions follow" is replaced by "versions", which the guideline's own
  vocabulary already uses for releases.

## Migration Plan

One commit changes `CHANGELOG.md`. No step reads the version from the preamble at build time, so no
rollback beyond `git revert` is needed.

## Open Questions

None.
