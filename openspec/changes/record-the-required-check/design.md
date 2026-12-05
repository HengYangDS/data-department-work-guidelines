## Context

"Prove and land" in `CONTRIBUTING.md` is where a maintainer learns what to do after the proof. It
already describes reading each Forge's own run at the head, and warns that the observation reads by
commit, so an earlier ref's run of the same head can make a Forge read `passed` first. What it does
not describe is the other half of that fact: GitHub's accepted branch refuses a push whose commit
carries no completed run of the required check. The first publication of any new commit to `dev`
therefore fails, and the failure arrives as a gap with a `next_action` that repeats the refused
probe.

The two facts come from one act and belong in one place. The paragraph that already speaks about
per-commit runs is where a maintainer meets both.

## Goals / Non-Goals

**Goals**

- A maintainer who reads "Prove and land" once can publish a new commit to `dev` without meeting
  the refusal, and can recognise the refusal if it comes anyway.
- The text names only operations ETHOS already provides, so nothing new is installed or configured.

**Non-Goals**

- Changing GitHub's branch protection settings, which the department head keeps as they are.
- Changing ETHOS, or asking it to name the peer's required checks for a consumer.

## Decisions

- **The step goes into the existing paragraph, not a new section.** The reader meets the per-commit
  rule where the run-reading rule already stands, and the section keeps its length and its shape.
- **The proposal ref is named as the route.** It is the ref the peer already receives, it runs the
  same workflow, and the engine already pushes refs of that shape
  (`ethos publish --ref refs/heads/proposal/LANE`); `.github/workflows/ci.yml` triggers on
  `proposal/**`, so the run happens on the same commit.
- **Both pushes are `ethos publish`.** The text says so, because the alternative — a manual
  `git push` — would be the bypass the publication spec forbids, and because a maintainer who has
  just seen a refusal will otherwise reach for one.
- **The refusal is quoted.** `GH006`, the check name and both refs let a maintainer match the gap
  and the Forge's answer without searching the attestation for the first time.
- **No spec delta.** The publication and verification requirements already say what must hold; the
  change describes how to meet them and contradicts neither, so `.openspec.yaml` sets
  `skip_specs` and the Changelog says no requirement changes.

## Risks / Trade-offs

- **The check name follows the workflow.** `verify (macos-latest)` is GitHub's rendering of the job
  and matrix entry in `.github/workflows/ci.yml`; a Change that renames the job or the matrix makes
  the quoted name stale. The text says the name is the workflow's, so a reader checks the file
  rather than trusting the quote.
- **A maintainer may still try the accepted ref first.** The refusal costs one refused push and no
  history, and the text names the recovery, so the cost stays bounded.

## Migration Plan

None. The text adds a step to a guide; no command, gate, workflow or setting changes.
