# Design

## Context

See `proposal.md` — Why. The trial findings are applied at the files that own the statements,
plus one new maintainer guide for the review cycle itself.

## Goals / Non-Goals

**Goals:**

- Fix the three defects ponytail-review found in the last Change.
- Turn the runner and download guides into numbered procedures and complete the land-and-publish
  steps.
- Remove the repeated statements and the unclear wording the other trials found.
- Record the review cycle as a maintained guide.

**Non-Goals:**

- Changing a gate, a requirement, the ETHOS pin, or the host Skill copy.
- Patching ETHOS-generated CI files or product-owned schemas.
- Retiring the foreign lane whose lease expired.

## Decisions

### 1. The review cycle lands as a maintainer guide

The review cycle is a repeatable procedure for maintainers, so it lands as a maintainer guide
(`docs/guides/review-and-improve.md`, role `how-to`) beside the landing and release guides, and
is listed in the guides index and in `CONTRIBUTING.md`. A decision record was rejected because
it records a lasting choice, not steps; the runbook under `build/evidence/` was rejected because
it is local, untracked evidence of this run, not a durable procedure; the
`data-department-work` Skill was rejected because it routes department work in other projects and
states no rule for changing this repository.

### 2. The existing guides are rewritten in place

The `writing-runbooks` findings are applied inside the existing guides without changing their
file names or links. Numbered steps state the action, its scope and the completion evidence.
`API_PATH`, `MAIN` and `ACCEPTED_HEAD` are added to the identifiers list in the same edit, as
that list's rule requires.

### 3. The upgrade note names the force condition

`skills-manager-cli skills set-source` refuses content that differs from the entry's. The Skill
README states that `--force` passes that refusal, only after the owner confirms, and drops the
tree URL repeated in its prose so the code block owns it.

## Risks / Trade-offs

- Rewording a guide can change its meaning; each rewritten sentence keeps the original rule and
  its owner link, and the check runs on the result.
- `CONTRIBUTING.md` step 4 is split into paragraphs rather than new steps, so the numbering of
  later steps stays unchanged.
