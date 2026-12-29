## Why

A second whole-repository review on 2026-12-29 (ponytail-audit, spec-aligner,
technical-writing, skill-stack-doctor, security review, the OpenCodeReview delegate
preview and the architecture walk) found reference and procedure gaps in the
guides, the Skill README and the rewritten-history map:

- `docs/guides/land-and-publish.md:50` and `docs/guides/README.md:40`: the retire
  apply command lacks `--expect-head OID` (ETHOS refuses without it) and
  re-prefixes `DIGEST` as `sha256:DIGEST`, while the receipt's `sha256` field
  already carries the prefix.
- `docs/guides/land-and-publish.md:33`: `ethos lane repair-signature
--corrections` as written has no file and applies nothing; the preview needs
  `--expect-head` and the returned command carries `--apply --authorize`.
- `docs/guides/publish-a-release.md:51-58`: step 5 asks to observe the Release
  and retire the Work Lane and proposal refs without naming a command.
- `docs/guides/retire-superseded-downloads.md:17-19`: no tool is named and
  "never a signed tag or asset bytes" reads against the page's purpose.
- `CONTRIBUTING.md:32` names a "protected external trust anchor" with no Git key.
- `.agents/skills/README.md`: says `digest` where the package field is
  `expected_digest`; says install again at the next tag (the tool's `set-source`
  re-points the entry); calls the deployed entries copies (they are links);
  uses short command names; and does not say the Skill's triggers mirror the
  task map.
- `.agents/skills/data-department-work/SKILL.md:3`: the description lacks the
  task map route "Improve a practice" while it is at the 60-word limit.
- `CONTRIBUTING.md:88-90,103-104`: restates the `skills` gate expiry condition
  and the two publish invariants their owners state.
- `system/gates.toml:5-6`: names the contributor procedure as the owner of the
  release's link check, which now lives in `docs/guides/publish-a-release.md`.
- `CONTRIBUTING.md:115-129`: mixes the CI generation fact with a runner
  admission procedure that has no guide home.
- `docs/reference/rewrite-map.md:22-27,34-36`: omits the `verdict` key, does not
  explain non-tag refs, and describes `old-projects.json` entries as if all had
  `attempts`.

## What Changes

- Fix the two command lines and the repair-signature sentence in
  `docs/guides/land-and-publish.md`; define `DIGEST` as the receipt's `sha256`
  field in `docs/guides/README.md`.
- Add the observe and retire commands to `docs/guides/publish-a-release.md`
  step 5.
- Clarify `docs/guides/retire-superseded-downloads.md`: name the Forge API
  tools and say what is never removed.
- Name the Git trust anchor key in `CONTRIBUTING.md`.
- Rewrite `.agents/skills/README.md` around `expected_digest`, `set-source`,
  links, full command names and the task-map mirror.
- Add "a practice improved" to the Skill description within 60 words and copy
  the new digest.
- Replace the restated expiry condition and publish invariants in
  `CONTRIBUTING.md` with links; correct the gate comment owner in
  `system/gates.toml`.
- Move the runner admission procedure to a new `docs/guides/admit-a-runner.md`,
  linked from the guides index and CONTRIBUTING.
- Complete `docs/reference/rewrite-map.md` from the JSON files.
- Record the change under `Unreleased`.

**BREAKING**: none.

Out of scope: editing the ETHOS-generated CI files (the reviewers' two low
security notes on mise version on GitLab and checkout credentials belong to the
installed product), the local GitLab remote scheme, and the host copy of the
Skill, which stays at `v11.2.0`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. No requirement text changes; `skip_specs: true`.

## Work duties

None.

## Impact

`.agents/skills/README.md`, `.agents/skills/data-department-work/SKILL.md`,
`.agents/skills/data-department-work/package.toml`, `CONTRIBUTING.md`,
`docs/guides/README.md`, `docs/guides/admit-a-runner.md`,
`docs/guides/land-and-publish.md`, `docs/guides/publish-a-release.md`,
`docs/guides/retire-superseded-downloads.md`, `docs/reference/rewrite-map.md`,
`system/gates.toml`, `CHANGELOG.md`.
