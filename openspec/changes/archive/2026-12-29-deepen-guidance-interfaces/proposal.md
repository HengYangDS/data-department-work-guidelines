## Why

A 2026-12-29 architecture review of this repository found five places where one rule or
placeholder is stated twice, or where a maintainer has to collect one fact from several pages:

- The edit step (step 4) of CONTRIBUTING paraphrases the restatement principle owned by
  `docs/communicate.md`, and carries the Skill `digest` procedure that belongs with the Skill
  package's README.
- DR-0005's Decision restates the Change-closure rule that `openspec/config.yaml` owns and
  DR-0005 names as its `current_owner`: the four outcomes, the withdrawn mark and the
  delta-merging sentence appear in both.
- `docs/README.md` "Maintain This Repository" states rules owned by the guidance-discovery
  specification and `docs/evolve.md`; `README.md` repeats the evidence-bounded claim.
- `CONTRIBUTING.md` asks a maintainer to "check the gate registry's expiry condition against the
  installed product", while the condition is a comment on `[proof_sets]` in `system/gates.toml`
  and no registry field declares it.
- The guides' placeholders (`OID`, `PEER`, `ACCEPTED`, `RELEASE`, `OWNER/REPO`,
  `GITLAB_REPOSITORY_URL`, `RELEASE_NOTES_FILE`, `CHANGE_ID`, `LANE`, `BRANCH`) are defined in
  three places, or not at all.

## What Changes

- CONTRIBUTING step 4: replace the paraphrased restatement clause with a link to
  `docs/communicate.md#write-for-fidelity-clarity-and-elegance`; move the Skill `digest` step to
  `.agents/skills/README.md` and leave a route to it.
- DR-0005: replace the Decision's restated closure rule with the decision and a pointer to
  `openspec/config.yaml`; Context, Alternatives Rejected, Consequences and Evidence stand.
- `docs/README.md` "Maintain This Repository" and `README.md`: keep routes to the owners of the
  claims (practice admission in `docs/evolve.md`, the evidence-bounded use claim in the
  guidance-discovery specification) and remove the duplicate sentence from `README.md`.
- `CONTRIBUTING.md` Check: name the `skills` gate and its expiry condition (both proof sets list
  it until the installed product selects it for `.agents/skills/**` itself) and the action when
  that holds.
- `docs/guides/README.md`: add an `## Identifiers` section defining the placeholders the guides
  and CONTRIBUTING use; point `CONTRIBUTING.md` and `docs/guides/publish-a-release.md` to it.
- Record the change under `Unreleased` in `CHANGELOG.md`.

**BREAKING**: none. No requirement, gate or profile section changes.

Out of scope: editing `openspec/config.yaml`; adding a field to `system/gates.toml`; changing
the ETHOS error details in `docs/guides/land-and-publish.md`; adding a glossary.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. No specification states a requirement these edits change; the rules they cite stay at
their owners. `.openspec.yaml` sets `skip_specs: true`. Searched `openspec/specs/*/spec.md`
for "restate", "normative owner", "evidence-bounded", "gate registry", "expiry", "Contributing"
and "task map"; the hits are the duties these edits obey (guidance-discovery "Unique normative
owner", "Evidence-bounded use claim", "Readers reach the owning section from one entry";
verification "A gate is declared in the repository's registry"), not requirements they alter.

## Work duties

None. No duty of a member or an Agent changes.

## Impact

`CONTRIBUTING.md`, `docs/decisions/dr-0005-change-closure-scope.md`, `docs/README.md`,
`README.md`, `docs/guides/README.md`, `docs/guides/publish-a-release.md`,
`.agents/skills/README.md`, `CHANGELOG.md`.
