# Design

## Context

See `proposal.md` — Why. The owners already exist: the publication
requirement for the publish promises, `docs/guides/land-and-publish.md` for the
landing procedure, `docs/guides/publish-a-release.md` for the release
procedure, the verification requirement for the `skills` gate's expiry, and
`docs/reference/rewrite-map.json` and `old-projects.json` for the map's data.

## Goals / Non-Goals

**Goals:**

- Every command a guide shows runs as written with the installed ETHOS 0.3.0-beta.3.
- Each rule lives at its owner; CONTRIBUTING links.
- The rewritten-history page matches the JSON files it describes.

**Non-Goals:**

- Editing generated CI files.
- Changing any requirement, decision record or task-map rule.
- Touching the host Skill copy.

## Decisions

### 1. `DIGEST` is the receipt's `sha256` field

The CLI prints `--receipt-sha256 sha256:<hex>`, and the receipt's `sha256` field
holds that full string. The guides index defines `DIGEST` as that field, and
the commands pass `--receipt-sha256 DIGEST`; the retire apply command also
passes `--expect-head OID`, which ETHOS requires (`expect_head_required`).
Alternative considered: defining `DIGEST` as bare hex and keeping
`sha256:DIGEST`. Both work, but copying the field verbatim is harder to get
wrong.

### 2. `repair-signature` is described as preview then its next command

The installed help shows `--corrections PATH` with `--expect-head` previews and
prints the bound apply command; `--apply` also requires `--corrections-sha256`,
`--reason` and `--backup`. The guide names the preview and says the returned
command applies it.

### 3. Release step 5 names the observe and retire commands

`gh release view vX.Y.Z --repo OWNER/REPO --json tagName,assets,url` or
`glab release view vX.Y.Z --repo GITLAB_REPOSITORY_URL` reads the Release;
`ethos lane retire landed --branch LANE --expect-head OID --json` and
`ethos publish --retire --ref refs/heads/proposal/LANE --probe-remote
--expect-head OID --json` preview the two retirements, and their printed
commands apply.

### 4. Runner admission moves to its own guide

The admission steps (`CONTRIBUTING.md:120-126`) are a procedure; the other
procedures are `docs/guides/` pages. They move to `docs/guides/admit-a-runner.md`
with the same sentences, the guides index lists it, and CONTRIBUTING links it.
The generation fact, the isolation link, the runner declarations link and the
publication-requirement link stay in CONTRIBUTING.

### 5. The Skill description gains "a practice improved" at 60 words

The task map has the route "Improve a practice" and the description at 60
words lacks it. "data qualified or changed" becomes "data qualified, changed",
"work verified or closed" becomes "work verified, closed", and "an update or
escalation" becomes "updates or escalations"; "a practice improved" is added.
The count stays 60 and the `skills` gate computes the new digest for
`package.toml`.

### 6. The restated sentences in CONTRIBUTING become links

The `skills` expiry bullet keeps the check and links the verification
requirement's anchor and the gate registry; the "Prove and land" paragraph
links the publication requirement. `system/gates.toml`'s comment names
`docs/guides/publish-a-release.md` for the release link check.

## Risks / Trade-offs

- The new guide takes sentences out of CONTRIBUTING; the old heading stays with
  its text replaced by a route, so no stable anchor is lost.
- The Skill digest must match the gate exactly; the `skills` gate report is the
  source, and `mise run check` re-runs it.
- The retire page's "never a signed tag or asset bytes" is rewritten to "never
  remove a signed tag, a Release's notes, or the bytes of a download that
  stays"; if the owner meant something narrower, the sentence is one edit.
