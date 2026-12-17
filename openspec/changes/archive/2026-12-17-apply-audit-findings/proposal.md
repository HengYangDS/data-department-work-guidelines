# Proposal: apply-audit-findings

## Why

A whole-repository audit on 2026-12-15 found five defects a reader meets directly:

1. [Prove and land](../../../../CONTRIBUTING.md#prove-and-land) names one of the two causes of a refused
   push. It quotes `GH006 … Required status check "verify (macos-latest)" is expected` and gives
   the proposal-ref route. On 2026-12-15 the same status arrived from a different cause: `aa62305a`
   carries an empty author and committer email, GitHub answered `verification.reason = no_user`,
   and no run of any ref could clear it. The trust requirement is stated only under
   [CI and runners](../../../../CONTRIBUTING.md#ci-and-runners), far from the step that has to meet it.
2. `.gitignore` lists `.ethos/state/`, which nothing produces: `.ethos/` holds `profile.toml` and
   `release.toml`, both tracked, and no `state/` exists.
3. `CHANGELOG.md` repeats that claim — the 11.1.0 note says the file "retains `build/`,
   `.ethos/state/`, and `.DS_Store`" — and reports "all 273 git-tracked files". The commit that
   wrote it, `c838107a`, tracks 277 files, and so does this Change's base `bb5bfeca`
   (`git ls-tree -r --name-only <commit> | wc -l`): the figure matches no state a reader reaches.
4. [docs/README.md](../../../../docs/README.md) restates the assessment split that
   [Assess Fairly](../../../../docs/grow.md#assess-fairly) owns, and drops that section's clause on who sees a
   tier while doing so, so the map reads as a fuller rule than the one it abbreviates.
5. `.config/mise/config.toml` states the release age as applying to every declared tool. The
   repository declares one tool, ETHOS, and the department head's instruction of 2026-11-18
   exempts his own repositories and tools from the age (recorded in the host's upgrade runbook).

## What Changes

- `CONTRIBUTING.md` names the signature cause beside the status-check cause, says the proposal-ref
  route cannot clear it, and names the repair that can.
- `.gitignore` drops the `.ethos/state/` line and the part of its comment that spoke of native
  local state; `build/` is the only generated output left.
- `CHANGELOG.md` records each change of this one under `Unreleased`, where it corrects the 11.1.0
  note on `.ethos/state/` and replaces the stale count with a form that cannot go stale. The
  released 11.1.0 section is not edited.
- `docs/README.md` keeps the link and the one-line purpose of "Assess a period" and drops the
  clauses naming who assesses whom.
- `.config/mise/config.toml` drops the comment. The setting and its value stay: the repository
  makes no exemption entry, because whether this Mise release applies an age to a tool declared by
  URL and checksum is unproved, and an entry that Mise ignores would read as compliance.
- No other tracked file changes.

## Capabilities

### New Capabilities

None. No new specification is introduced (`skip_specs: true`).

### Modified Capabilities

None. Searched `openspec/specs/` for any requirement on the repository's own ignore file, changelog
or task map. `guidance-discovery` requires one normative owner and says a Change that alters a
duty edits the topic and adds no restating requirement; this Change alters no duty and removes a
restatement. `publication` and `verification` state release and CI obligations, which these edits
do not touch. No requirement is contradicted or narrowed (`skip_specs: true`).

## Work duties

None. The change alters no duty of a member or an Agent, and no rule on the same act exists to
change: searched `docs/` for any statement about the repository's own files and found none, so the
charter and its topics say nothing about what `.gitignore`, `CHANGELOG.md`, `docs/README.md` or a
Mise comment may contain. The one rule this Change acts under, the width declared in
`.editorconfig` and stated by [making a change](../../../../CONTRIBUTING.md#make-a-change) step 4, is obeyed
and not restated.

## Impact

A contributor who meets a refused push can tell the two causes apart and knows no run clears a
missing signature. A reader of the ignore file and the changelog stops being told about a path
that does not exist, and the map stops competing with the topic that owns the assessment rule.
