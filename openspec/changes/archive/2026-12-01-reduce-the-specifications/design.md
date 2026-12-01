# Design

## Context

See the proposal for why. Each SHALL, SHALL NOT, MUST and "must" sentence and each THEN clause of the
removed requirements was traced, read-only, to the file that now holds it, against installed ETHOS
0.2.0-beta.12 and the repository at `ddf7c322`. D2 gives the result.

## Goals / Non-Goals

**Goals:** eleven requirements in three specifications, one each for readers, citing projects and
maintainers; every statement of a removed requirement accounted for; values left to the declarations that
hold them; no statement that is false of the repository today.

**Non-Goals:** the content of the charter and the topics (B4 takes up the reading rules that leave here);
the final form of a requirement (one behavior each, scenarios without SHALL, a stated check), which waits
for the DR-0006 rewrite and its following Change; the gate registry (D5); ETHOS's private-peer redaction
markers in DR-0001 and DR-0004 (D7).

## Decisions

### D1. Three existing capabilities stay

`guidance-discovery` holds the promises to readers, `publication` those to citing projects and
`verification` those to maintainers; `quality` and `repository-governance` retire. OpenSpec asks to reuse
an existing capability's exact path rather than add a near-duplicate name, and links to these three paths
survive. OpenSpec 2.0.0, the copy that installed ETHOS bundles and runs for its `openspec` gate and the
archive, deletes a main specification whose last requirement a delta removes only when the Change's
`.openspec.yaml` declares `retire_capabilities: true` (`dist/utils/change-metadata.js`,
`dist/core/specs-apply.js`); this Change declares it. The Purpose of `publication` and `verification` is
edited in their main specifications to match what they now hold.

Alternative: three new capabilities named for the audiences. Rejected: every link to a specification would
change for a rename, and the existing names already match the audiences.

### D2. Where each removed requirement goes

"Remaining" names a requirement of the three specifications; "ETHOS" is installed ETHOS 0.2.0-beta.12;
"leaves" means no file keeps the statement, for the reason given.

| Removed requirement | Where its statements go |
| --- | --- |
| Task-oriented guidance discovery | Remaining "Readers reach the owning section from one entry": the entries, the routes, the urgent route, the high-risk boundaries. How a topic opens and reads, and shows when to start, stop and verify: the communication topic states a weaker general form, and B4 brings these rules into the charter. Contributing step 4: read a changed page as rendered at the desktop reading width. Leaves: the diagram and SVG rules, since `docs/` holds no diagram; the rule that no code example, unused reference, hidden label or image stands in for a route, since README and the task map route only by links today, and the links check resolves each one |
| Reading guidance is independent of tool installation | Remaining "Reading needs no installation and the Skill only routes"; remaining "Verification is installed ETHOS's full proof": the verification prerequisite, and repository code only for an unowned duty, which also covers a maintenance toolkit. Contributing release step 4: no download or bundle is attached |
| Semantic coverage requires editorial review | Remaining "Unique normative owner", scenario "A Change alters a duty": one owner or an authorized removal. ETHOS's documentation registry: no second rule, playbook or template store. Leaves: the comparison with the former guideline and its draft, which is finished |
| Governance and decision reading follow the reader's task | Remaining "Readers reach the owning section from one entry": Contributing as the one maintainer entry, its scenario, and the rule that Contributing keeps each owner's authority, obligation strength, permissions and evidence limits. ETHOS's documentation registry: when a decision record is due and what it keeps |
| Version identity follows SemVer compatibility | Remaining "Versions follow the compatibility of the public surface", whose scenario keeps the migration guidance for any retired command. ETHOS: one strict SemVer value in `VERSION`, no competing manifest. Leaves: the shell-command example, a finished migration |
| Hosted documentation verification begins from a Git checkout | ETHOS's CI model: checkout first, one command and one set of inputs on both Forges. `.config/ci/verification.toml`: the runner label and platform, and no container image. Remaining "Verification is installed ETHOS's full proof" and "An edition is released on a Forge by that Forge's own evidence": a YAML file or a local check is not hosted evidence |
| Changelog structure follows Keep a Changelog | ETHOS: the Keep a Changelog format, its categories and one `Unreleased` section. Remaining "Unique normative owner": each duty change recorded. Leaves: human review of each entry's usefulness, which has no consumer |
| Release operations are reproducible from the contributor route | Remaining "An edition is released on a Forge by that Forge's own evidence", including how a recreated tag is qualified; Contributing, "Publish a release" |
| Remote download retention is bounded and truthful | Contributing release step 4: an edition attaches no download or bundle, and withdrawn downloads stay withdrawn. Contributing, "Retire superseded downloads", which also asks that the next edition's Changelog record a withdrawal. Remaining "Published history changes only by the recorded decision": tags and original notes stay |
| Per-Forge runner isolation protects source verification | Remaining "Review and protected CI are isolated". `.config/ci/verification.toml`: the label, the Runner tags, the platform. Contributing, "CI and runners": tagged-only Runners, their access levels, the admission test, the rule for credential-bearing paths. ETHOS's projection check: CI files match the declaration. Leaves: the claim that the projection check refuses a declared Linux job or a shared Runner tag (false, D6); the emulation scenario, since no declared host emulates; the description of the private peer's transport (D7) |
| Release identity binds VERSION, the Changelog, and the signed tag | ETHOS's tag admission. Remaining "An edition is released on a Forge by that Forge's own evidence": a heading, branch or CI result is no release. Contributing, "Publish a release": the cut moves the `Unreleased` notes. Leaves: earlier untagged editions, history |
| Source-event tag routes match the release family | ETHOS's CI model; `.ethos/release.toml` |
| Proof uses only installed shared checks | Remaining "Verification is installed ETHOS's full proof", including the registry's rule as a scenario. `system/gates.toml`: why each of its two gates is listed |
| Reader interpretation is reviewed without staged adoption theater | Moves unchanged to `guidance-discovery` |
| Common CI semantics have one CUE owner | ETHOS's CI model and projection check; `.config/ci/pipeline.cue` and `.config/ci/verification.toml`. Remaining "An edition is released on a Forge by that Forge's own evidence": one Forge proceeds without the other |
| Current commands and CI names remain executable | ETHOS's CI model (job names); `.config/ci/verification.toml` (one platform). Contributing step 4: check each command a change adds or alters against its installed `--help`. ETHOS checks `ethos` commands only in shell code blocks, which this repository does not use |
| Live links qualify the published edition | Remaining "An edition is released on a Forge by that Forge's own evidence", with the unselected peer's failures pending. ETHOS: offline source link checks and the shipped Lychee policy. `system/gates.toml` declares the live link gate; Contributing release step 5 runs it |
| Local references resolve to delivered source | ETHOS's `markdown-links` check |
| Configuration placement follows native ownership | ETHOS: where each check's configuration lives, and the shipped policies. Leaves: the concern-local Prettier and Lychee files, which do not exist; the old mixed directory, history |
| Native selected inputs retain literal identity | ETHOS's gate adapters |
| DDWG source selects one English reader corpus | `.ethos/profile.toml` (the normative sources); remaining "Unique normative owner"; Contributing step 4 (English, the department's terms, meaning read against communication); the task map (history is context) |
| Installed prose checks govern English and department terms | ETHOS's `prose` check; `.config/checks/vale/`. Leaves: "replaced pipelines retire", history |
| Repository reuse rights have one MIT grant | `LICENSE`; ETHOS's license check. Leaves: the retired private package and draft license, history |
| Contributor exclusions travel with source | `.gitignore` |
| Publication peers preserve the governed commit graph | Remaining "Published history changes only by the recorded decision": the same signed graph, protected branches with required source checks and trusted signatures, and its scenario. ETHOS's fast-forward release mirror, declared in `.ethos/release.toml`. Contributing, "CI and runners": each Forge's history settings |
| DDWG selects native source and branch parameters | ETHOS: the branch roles, the publication routes, tag admission, lane admission. `.ethos/release.toml`, `.config/ci/verification.toml` and `openspec/config.yaml`; Contributing, "Make a change" |
| Published history changes only by the recorded decision | Moves to `publication` under the same name and merges "Publication peers preserve the governed commit graph". Its body now names the branches by role (D4) and refers to its scenarios for what the rewrite may change, instead of listing it: the merged text has to fit the 500 characters that strict validation allows an added requirement, and the scenarios already list each change, with "keeps its name and message" and "having lifted protection only while the rewrite ran" moved into them |

### D3. Four requirements are replaced, not modified

OpenSpec 2.0.0 refuses a MODIFIED block that omits a current scenario, and refuses one name in both ADDED
and REMOVED (`dist/core/specs-apply.js`). Three requirements lose scenarios and the version requirement
replaces its one scenario, so each is removed and returns under a new name: "Readers reach the owning
section from one entry", "Reading needs no installation and the Skill only routes", "Versions follow the
compatibility of the public surface" and "Verification is installed ETHOS's full proof". Links point to the
specification file, not to an anchor, so they resolve before and after the archive.

### D4. Values stay in declarations

The specifications name the accepted and release branches and the release tags by role. Installed ETHOS's
repository paradigm fixes the branch roles; `.config/ci/verification.toml` carries them for CI as
`accepted_branch` and `release_branch`, and `.ethos/release.toml` declares the tag pattern. `ethos publish`
derives a publication request only for the refs named with `--ref`, so the release commands in
Contributing name the branches through those keys. Two names that no declaration holds stay in the rewrite
scenario, `ddwg-film` and `ddwg-essentials-film`; they come from the base requirement, and DR-0006 calls
them the film repositories.

### D5. The gate registry stays

Installed ETHOS takes profile-native proof roots only as `code_correctness_gates` and rewrites each
profile gate's `toolchain`, `execution_mode` and `tool_adapter` (`repository/policy/gates.py`,
`_profile_declaration`). Moving `system/gates.toml` into the profile would declare `external-links`
differently from the shipped `markdown-links` it mirrors and name `skills` a code-correctness gate. The
plan's condition for the move is not met, so the registry stays until installed ETHOS selects `skills` for
the Skill paths itself. The full proof at `ddf7c322` ran nine gates under the registry; a later move
compares against that set.

### D6. Statements that are not true today leave

The base says the projection check refuses a declared Linux job or a Runner tag shared by review and
protected jobs; installed ETHOS's CI model accepts both, and the projection check refuses only CI files
that differ from the declaration. The base and Contributing say that maintenance needs only installed
ETHOS, while Set up also needs Mise and Git with an SSH signing key, step 3 of making a change needs the
OpenSpec CLI, which installed ETHOS does not put on the path, and a release needs `gh` or `glab`. The new
requirement says that verification needs only installed ETHOS, which the locked Mise configuration
installs, and Contributing names the other prerequisites. The base also says that both Forges run the
projection check before any effect and that the full host graph is the one local verification command,
neither shown; the new text says what holds: the full host graph verifies the head that lands, locally,
and each pushed head on each Forge.

### D7. The transport description leaves; the redaction markers stay

The public-text audit of B2 asked to keep the rule of the scenario "Registration tunneling leaves other
credential paths exposed" and drop its description of the private peer. The scenario leaves with its
requirement, and "CI and runners" in Contributing keeps the rule. The links to the private GitLab peer in
DR-0001 and DR-0004 are ETHOS's private-peer redaction markers
(`repository/paradigm/peer_identity.py`); the host resolves nowhere, and changing the markers is ETHOS's.

### D8. What the committee listed, and where it differs

"Citations name a signed release tag" has no base sentence: the README tells readers to name a signed
release tag, and the charter's guideline stewardship asks for the signed tag for exact released content. The
requirement makes that public promise a specification so that a change to the README is reviewed against
it. A fixed set of reader questions walked at every release, with kept evidence, has no current statement or
artifact; "Reader interpretation is reviewed without staged adoption theater" keeps today's promise instead.
The Changelog's record of each duty change stays in "Unique normative owner" rather than also in the version
requirement. The scenario that asks the communication topic to quote its definition word for word stays as
it is; which copy of the definition governs is a content question for the department head with B4.

## Risks / Trade-offs

- [The topic-opening and reading-form rules are now stated only in a weaker form] → B4 brings them into
  the charter.
- [No check reads Forge-side state: branch protection, Runner access levels, credential paths] → the steps
  in Contributing and the re-read after each change; ETHOS's request 9 asks to declare Forge settings by
  role.
- [Links to removed requirements or retired specifications break] → every link from tracked files is
  repointed to a remaining file, and the `markdown-links` check resolves local links.

## Migration Plan

The implementation commit, its tasks commit and the archive commit land on `dev` together through ETHOS,
so `dev` never carries the links to the remaining specifications without the archive that fills them. The
archive deletes `openspec/specs/quality/spec.md` and `openspec/specs/repository-governance/spec.md`. A
revert of the landed commits restores them.
