## Context

See [proposal.md](proposal.md) — Why. The constraints that shape the approach:

- Installed ETHOS 0.2.0-beta.14 arms a reference-transaction hook that refuses a declared release
  tag (`.ethos/release.toml`, `[protected_refs] tags = ["v*"]`) it has not admitted, and the refusal
  names `ethos land --release`. Its `--help` lists `--release`, `--expect-head`, `--release-head`
  and `--tag`, and says the tag "the committed version names; given, it must equal that name".
- `.ethos/release.toml` sets `[release] mirror = "accepted_ff"`, so the release branch follows the
  accepted one, and step 3 already waits until both branches hold the cut commit.
- `gh release create --help` (`gh` 2.107.0) lists `-t, --title`; `glab release create --help`
  (`glab` 1.138.0) lists `-n --name` and states no default.
- The paragraph under the [Check](../../../../CONTRIBUTING.md#check) table defines `OID`, `ACCEPTED`
  and `RELEASE`; nothing defined `PEER` or `OWNER/REPO`.

## Goals / Non-Goals

**Goals:**

- Each command steps 3 and 4 name reads in its installed `--help` and, followed literally, gives the
  result the proposal describes.
- Every placeholder steps 3 and 4 use, `OID`, `ACCEPTED`, `RELEASE`, `PEER`,
  `RELEASE_NOTES_FILE`, `OWNER/REPO` and `GITLAB_REPOSITORY_URL`, is defined on the page. The
  page's other placeholders, such as `CHANGE_ID`, are out of scope.

**Non-Goals:** the proposal's out-of-scope boundary. Of it, the tool that writes the notes needs a
word: the form is short enough to state, and `notes.py` from the 11.0.0 release stays local
evidence under `build/evidence/cut-release-11-0-0/release-notes/`. If release notes move into ETHOS
or a tracked tool later, step 4 would name that command instead of the form.

## Decisions

- **Step 3 names the ETHOS route, not the hook.** The step states the command and that `git tag`
  is refused for a release tag; the hook's gap codes stay with ETHOS, which may rename them.
  Alternative considered: keeping "sign an annotated tag" and adding a note; the step would still
  lead a reader to the refused command first.
- **`--release-head OID`, not a new placeholder.** When step 3 releases, both branches hold the cut
  commit and the release branch mirrors the accepted one, so both heads are `OID`. Alternative
  considered: a `RELEASE_OID` read from `git rev-parse RELEASE`; here it always equals `OID`, as the
  command the refusal named for 11.0.0 shows, and would need its own definition.
- **Step 4 states the notes' form, not a procedure to make it.** The form is three facts: the
  `History:` line, the section without its heading, links absolute on that Forge at the tag.
  Alternative considered: committing `notes.py` as a tool; a tool for one step a few times a year
  adds an owner and tests for little, and the form already decides the output.
- **Both Forges' commands name the title.** `glab` named the 11.0.0 Release `v11.0.0` without
  `--name` (`build/evidence/cut-release-11-0-0/delivery-0ca79943.md`, section "GitLab"), but its
  help states no default; naming it in both commands keeps the steps from relying on one Forge's
  undocumented behavior.
- **A later peer's notes carry the same section.** The proposal's reading of "unchanged notes"
  decides it; step 4's first sentence already makes each peer's links its own.

## Risks / Trade-offs

- [A later ETHOS release renames or changes `ethos land --release`] → the rule in Contributing to
  check each command against its installed `--help` applies at each edit, and the hook's refusal
  names the current command.
- [The reading of "unchanged notes" is contested] → the proposal states it, and a contrary
  reading would need the scenario changed, not these steps.
