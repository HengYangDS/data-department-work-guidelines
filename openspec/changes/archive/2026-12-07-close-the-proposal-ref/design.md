## Context

The proposal-ref path exists because GitHub's accepted branch requires the workflow's own check on
the exact commit, and a commit the branch has never carried has no such check: the first push is
refused with `GH006` and the run that would have created the check never starts. Publishing the
same head to `refs/heads/proposal/LANE` runs the workflow and makes the accepted push possible.
That was written into "Prove and land" on 2026-12-05. Nothing then said what happens to the ref.

On 2026-12-07 the Forges still carried three of them: GitHub held
`proposal/20261205-record-the-required-check` at `39227b40` and
`proposal/20261205-work-20261205-rebind-ethos-beta-13` at `b1877022`; GitLab held the second at
`319f4dfc`. GitLab never had the first. `ethos publish --retire --probe-remote` derived one request
for all three, matched each per-peer expected value, and applied it at 13:45:39 (`pass`, `retired`);
`git ls-remote --heads` then read only `dev` and `main` on both Forges.

ETHOS owns the behaviour and the guide only needs to point at it. Its command plane derives the
retirement of "a proposal or legacy role ref whose content an accepted peer branch contains", and
its glossary says a proposal ref "projects a trusted object for review … never becomes an authoring
lane". So the guide states the step and the condition, not the mechanism.

## Goals / Non-Goals

**Goals:**

- A maintainer who follows "Prove and land" finishes with no proposal ref left open on any peer.
- The step uses the native derive, receipt and apply form, so every peer's state is checked before
  the ref is removed.

**Non-Goals:**

- Not changing when a proposal ref is used; the 12-05 rule stands.
- Not restating ETHOS's contract in this repository's words.
- Not covering `work/*` lanes: `ethos lane retire` owns those.

## Decisions

1. **The step sits directly after the paragraph that introduces the proposal ref.** A reader there
   already has the ref and its run in hand; a separate section would separate a ref from its use.
2. **The condition is one clause.** "A proposal ref is retired only while the accepted branch
   contains its content" is what a maintainer needs; the mechanism stays with ETHOS's help.
3. **The receipt's per-peer expected value is read before applying.** On 12-05 GitLab never had one
   of the two refs, so its entry in the request was absent-to-absent; applying blind would have
   hidden that difference rather than shown it.
4. **No spec delta.** Retiring a review ref that the accepted branch already contains adds no
   requirement to the publication, verification or guidance-discovery specs and narrows none;
   `.openspec.yaml` sets `skip_specs` and the Changelog records the addition.

## Risks / Trade-offs

- **A retired ref is gone as a review handle.** Its commits stay reachable from `dev`, and the
  request and result are kept as evidence; nothing unique is lost.
- **The section grows by one command pair.** The alternative — leaving it implicit — is what left
  three refs open for a day and a half.

## Migration Plan

Land the paragraph on `dev`. No repository state changes and nothing to back-fill: the three refs
from 12-05 were retired on 12-07 at 13:45:39, and this Change's own proposal refs are retired by the
step it adds.
