# Changelog

All notable changes to the Data Department work guidelines are recorded here.
The format follows
[Keep a Changelog](https://keepachangelog.com/), and versions
follow [Semantic Versioning](https://semver.org/).

For release states and publication rules, see
[publishing a release](docs/guides/publish-a-release.md#publish-a-release).
Earlier branch editions had no versioned release tags; their original records
remain in Git history rather than being relabeled as formal SemVer releases.

## [Unreleased]

### Changed

- The repository runs ETHOS 0.3.0-beta.4: `.config/mise/config.toml` declares it in place of
  0.3.0-beta.3, and native `mise lock` holds it with the same three platforms. This release
  moves the generated GitHub workflow to `jdx/mise-action` v5.8.0, adds the default forge
  template set and the `document-role-home` reporting obligation, and accepts `style` in the
  commit grammar. No requirement of a specification changes (`skip_specs`).
- The escalation example in the communication page follows its four-part order; the
  human-agent page states each of two duties once; and the data page uses the five
  responsibility names for owners throughout (Change `fix-last-pending-guideline-items`).
- The charter again requires the authority to waive an obligation itself; the root README
  says who answers for a fact, a decision and an action; and the human-agent page checks
  the conditions in the before acting section (Change `fix-terms-review-findings`).
- The consumer register records `architecture-publications` at `v11.6.0`, 2027-01-01 reply
  (Change `record-consumer-v11-6-0`).
- The land guide puts `--peer PEER` on the retire preview only and calls `no_run` a blocking
  gap; the guides index defines `TREE_URL` (Change `fix-guide-review-findings`).
- Eight guideline pages state pending faults in their owning sentences: the purpose wording,
  the Agents term, the stop-and-escalate wording, decision-owner naming, the meeting-heading
  link, the delivery state, the disagreement classification, and the availability and grain
  definitions (Change `fix-pending-guideline-faults`).
- The README, communication, data, delivery and human-agent pages state the remaining local
  guideline faults in their own sentences (Change `fix-remaining-guideline-faults`).

## [11.6.0] - 2027-01-01

### Changed

- The contributor check adds an `ethos status --json` reading to the ETHOS release step and
  points the spelling increment and the `skills` gate to one table of interim holds in the
  ETHOS request register; the land, runner and download-retirement guides state each step as a
  section and the release guide cites those sections by anchor; and the land guide states how
  long `build/evidence/` stays (Change `apply-followup-findings`).
- The ETHOS request register records Requests 25, 26 and 27 as answered 2026-12-31 with
  their local holds and exits, and the consumer register records `architecture-publications`
  at `v11.5.0`; the charter joins two sentences, and the decision topic and runner guide each
  lose a restated clause (Change `record-replies-and-prose`).
- The land guide states that `ethos publish --retire --peer PEER` retires one peer's proposal
  ref alone, so an unreadable peer holds only its own retirement (Change
  `per-peer-proposal-retire`).
- The land guide states that a GitHub run no hosted runner took reads `unacquired` with gap
  `hosted_run_unacquired`; the request register's purpose and the reference index include the
  interim holds that wait on no ETHOS request; and Request 25's exit also names the digest
  pointer in the contributor guide (Change `fix-review-findings`).

## [11.5.0] - 2026-12-31

### Changed

- The release guide states that GitHub's protected branches refuse a push until the required
  check has passed on that commit, so a commit with no run there needs a proposal ref first; the
  land guide says a Forge read that could not get an answer is repeated; and
  `openspec/config.yaml` states that a Change's own relative links resolve from its pre-archive
  directory (Change `close-procedure-gaps`).
- The release guide cuts an edition when the department head asks or when a citing project needs
  a change that only a signed tag can carry, with Changes landing on `dev` between editions; the
  consumer register records `architecture-publications` at `v11.4.0` and removes `ddwg-film`,
  which pins a commit and hashes rather than a tag; the request register records Requests 23
  and 24 as sent and answered (Change `state-release-cadence`).

## [11.4.0] - 2026-12-30

### Changed

- A release now reaches its consumers: `docs/reference/consumers.md` records the projects that
  cite a release, `docs/reference/ethos-requests.md` records what waits on ETHOS, the release
  guide moves each consumer pin and the installed Skill, and evidence is written to the main
  checkout's `build/evidence/` from the start (Change `track-consumers-and-requests`).
- The prose pass removes the reviewed AI-writing patterns and renames four headings, now
  `#make-meetings-produce-a-decision-or-a-named-change`, `#set-the-delegation-boundary`,
  `#report-the-state-reached` and `#observe-the-system-through-measures`; every in-tree link is
  updated and the decision records keep their historical text (Change `improve-writing`).
- The department-work Skill names work categories instead of mirroring the task map, keeps its
  reading procedure and worked example one level deep in `references/reading-a-release.md`, and
  the Skill README states the working upgrade and digest commands (Change `optimize-skills`).
- Duties that lived only inside labelled examples now have body owners: consumer migration and
  the Agent limit on use admission in `docs/governance/data.md`, and preserving failed runs in
  `docs/governance/decide.md`; the verification specification states its proof obligation and the
  repository-code restriction as two requirements, and the charter, SECURITY and the guides name
  the owners they cite (Change `optimize-specs-and-guidance`).
- The eight policy topics now live under `docs/governance/`, with a directory README there and
  the task map at `docs/README.md` unchanged; the moved anchors are `docs/governance/charter.md`,
  `decide.md`, `deliver.md`, `data.md`, `communicate.md`, `human-agent.md`, `evolve.md` and
  `grow.md`, and the publication requirement states that a moved section leaves no pointer page
  while the Changelog names the move (Change `move-policy-topics-to-governance`).
- The CI supply moves to Mise 2026.12.21: `verification.toml` raises `mise_version` from
  2026.12.7 and the generated GitHub workflow follows it; the `jdx/mise-action` pin stays
  with the installed ETHOS model (Change `update-supply-chain`).

## [11.3.0] - 2026-12-30

### Added

- The maintainer guide [review and improve the repository](docs/guides/review-and-improve.md)
  states the review cycle: survey what applies, run read-only lenses, verify each finding, fix at
  the owner, land a batch, re-review and stop when a fresh pass finds no repository change.
- The history rewrite of [DR-0006](docs/decisions/dr-0006-decided-history-rewrite.md) is applied
  on both Forges: 1,326 commits and 55 tags were replaced, the new projects were restored and
  the old ones deleted. The accepted branch now tracks the map from each replaced commit and
  tag object to its counterpart in the [rewritten history map](docs/reference/rewrite-map.md),
  with the old projects' runs, pipelines and pull or merge requests beside it. No requirement
  of a specification changes (`skip_specs`).

### Changed

- The maintainer guides state their reader contract and each opening names who runs it, its precondition and its end state; a Changelog entry states the outcome once and names its Change; `publish-a-release.md` points the hosted observation at `land-and-publish.md`; and the rewritten-history JSON files describe their own fields; the decisions-index column change waits on ETHOS Request 22 (Change `apply-architecture-review-findings`).
- The skill-trial findings: the Skill README notes that `set-source` refuses changed content until
  `--force` and drops the URL its prose repeated; `CONTRIBUTING.md` wraps its lines within the
  declared width, adds version checks to its setup, splits its edit step into paragraphs, removes
  its repeated runner links and links the review guide; the rewritten-history map names the `id`
  field of `github_runs` and `gitlab_pipelines`; the runner and download guides are numbered
  procedures with the `API_PATH` placeholder and the irreversibility of removal; the
  land-and-publish guide names the closeout and publish commands and the `MAIN` and
  `ACCEPTED_HEAD` placeholders and moves the cancelled-run note to its observe step; the release
  guide states that a published tag is never moved and points the proposal-ref retirement at the
  land-and-publish step.
- The review's remaining opportunities: the decisions index says the tag in its ETHOS docs link
  follows the Mise pin, the guides index states the same-edit rule for a new placeholder, and the
  gate registry points the `skills` expiry condition at the verification requirement.
- The second review's fixes: the guides' retire and repair-signature commands now pass the flags
  ETHOS requires, and `DIGEST` is the receipt's `sha256` field including its prefix; the release
  guide's step 5 names its observe and retire commands; the runner admission procedure moved to
  [admit a runner](docs/guides/admit-a-runner.md); CONTRIBUTING links the restated expiry condition
  and publish invariants and names the Git trust anchor key; the Skill description gains "a
  practice improved" within 60 words, and the Skill README describes `set-source`, links and
  `expected_digest`; the rewritten-history map describes `verdict`, non-tag refs and each
  old-project list.
- Each restated statement in the guides and CONTRIBUTING now links its owner: the publication
  requirement and the release guide name "its `updated_by` chain of decision records" for the
  rewrite's amendments; CONTRIBUTING links the `skills` gate's expiry condition and the
  publication protections; the land-and-publish guide points the trust requirement at the
  publication requirement and splits its procedure into six numbered stages; the guides index
  defines the six missing placeholders and the release guide points to it; the rewritten history
  map drops the counts its JSON files hold; and the Skill README adds `skills deploy`.
- The department work Skill now names every route its [task map](docs/README.md) offers: its
  description and "When to Use" list gain establishing authority, failure diagnosis,
  grade or hiring-bar expectations and promotion, within the `skills` gate's 60-word
  description limit.
- Each rule now has one live statement: the edit step of CONTRIBUTING links the restatement rule to
  [communication](docs/governance/communicate.md#write-for-fidelity-clarity-and-elegance) and routes the
  Skill digest step to the [Skill README](.agents/skills/README.md), which states it; DR-0005's
  Decision points to the closure rule in [OpenSpec configuration](openspec/config.yaml); the
  task map routes practice admission and the [evidence-bounded use
  claim](openspec/specs/guidance-discovery/spec.md) to their owners; CONTRIBUTING links the
  `skills` gate's expiry condition to the gate registry and the verification requirement; and the
  [maintainer
  guides](docs/guides/README.md) define the procedure's placeholders once.
- [DR-0014](docs/decisions/dr-0014-rewrite-conditions-in-the-records.md) records the repository
  owner's choice of 2026-12-28 that the one rewrite's conditions live in the decision records. The
  publication requirement [Published history changes only by a recorded
  exception](openspec/specs/publication/spec.md) replaces "Published history changes only by the
  recorded decision": the two Forges' signed graph, the protections and three general scenarios
  stay, six rewrite mechanics scenarios leave, and the requirement names the records that hold
  the conditions. The charter's "From Principle to Action" routes to the task map for the topic
  list, the "Prove and land" procedure in CONTRIBUTING moves to [land and
  publish](docs/guides/land-and-publish.md), the decision-record form link names ETHOS
  v0.3.0-beta.3, and the translation entry above no longer names the archived OpenSpec Changes.
- Translate the two decision records DR-0003 and DR-0011 and their index rows into English, and
  rename the `中文` column heading to `Chinese` in `docs/governance/data.md` and `docs/governance/grow.md`. Chinese
  stays only where it is a quoted original or a department name: 信、达、雅, 译例言 and 尔雅 in
  [communication](docs/governance/communicate.md#write-for-fidelity-clarity-and-elegance); the department's
  Chinese function names in [data](docs/governance/data.md) and grade-band, grade and tier names in
  [grow](docs/governance/grow.md); and the department head's quoted words 「把 12.5 也升上去」. No requirement
  of a specification changes (`skip_specs`).
- The repository runs ETHOS 0.3.0-beta.3: `.config/mise/config.toml` declares it in place of
  0.3.0-beta.2, and native `mise lock` holds it with the same three platforms. This release fixes
  `ethos publish --rebuild` for a re-created release tag bound by a re-tag receipt or an applied
  rebuild, publishing it on the proof its original release record embeds rather than under
  today's CHANGELOG heading grammar. The generated GitHub workflow pins `jdx/mise-action`
  v5.7.0, as the release's CI model declares. No requirement of a specification changes
  (`skip_specs`).
- The repository runs ETHOS 0.3.0-beta.2: `.config/mise/config.toml` declares it in place of
  0.3.0-beta.1, and native `mise lock` holds it with the same three platforms. This release fixes
  the pre-push hook that validated the Attestation set again for every pushed ref. No requirement
  of a specification changes (`skip_specs`).
- The repository runs ETHOS 0.3.0-beta.1: `.config/mise/config.toml` declares it in place of
  0.2.0, and native `mise lock` holds it with the same three platforms. `openspec/config.yaml`
  gains the paradigm's shared design rule on derived measures and protected outcomes. No
  requirement of a specification changes (`skip_specs`).
- [DR-0013](docs/decisions/dr-0013-recreate-forge-projects.md) records the repository owner's
  choice of 2026-12-23 to re-create the project on both Forges for the rewrite DR-0006 records. The
  publication requirement "Published history changes only by the recorded decision" now allows an
  old project to be deleted and says what must hold first: a tested copy of its commits, two
  verified new projects, a complete list of its runs and requests, and the owner's approval. This
  change deletes nothing.
- [DR-0012](docs/decisions/dr-0012-remove-agent-co-author-lines.md) records the repository owner's
  choice of 2026-12-23 that the rewrite DR-0006 records also removes co-author lines that name an
  agent, with the blank line above each. Eight commits of that day on `dev`, none of them in a
  release, carry one. The publication requirement "Published history changes only by the recorded
  decision" is amended to allow it. [Make a change](CONTRIBUTING.md#make-a-change) says that a
  commit names no agent as author, committer or co-author and carries no line such as "Generated
  with Claude Code".
- The [decision records](docs/decisions/README.md) and every page's front matter now follow the
  document form of installed ETHOS 0.2.0. Three records that were removed on 2026-09-25 return as
  they last were, each marked as no longer governing: DR-0002 and DR-0003, now deprecated, and the
  ETHOS adoption decision of 2026-07-12. That decision was DR-0004 until the official Change
  lifecycle was written under the same number; it returns as DR-0011, superseded by DR-0004.
  Thirteen pages drop the retired relation `canonical_for` from their front matter. No ruling in
  force and no topic's text changes. No requirement of a specification changes (`skip_specs`).
- A Change that moves the locked ETHOS release also repairs each gap that the repository
  paradigm reports, required or not, or names who repairs it and when
  ([Check](CONTRIBUTING.md#check)).
- The repository runs ETHOS 0.2.0: `.config/mise/config.toml` declares it in place of
  0.2.0-beta.18, and native `mise lock` holds it with the same three platforms. 0.2.0 is the
  first stable release after 0.2.0-beta.18; its Changelog entry adds a `CLI Surface` section
  to ETHOS's product design contract, admits a stable version tag in ETHOS's release
  pipeline, and overrides `css-select` to 7.0.0 in ETHOS's own supply tree. The release was cut
  without a release candidate or the 72-hour and 7-day adopter observation the distribution
  specification requires, under the waiver DR-0053 records, and lists what it does not qualify.
  The guidelines, the gates and the declared commands do not change. No requirement of a
  specification changes (`skip_specs`).
- The GitHub peer's role in `.ethos/release.toml` is `public_distribution` in place of
  `independent_distribution`, so the history rebuild DR-0006 records, as DR-0010 extends it,
  resolves GitHub as its public peer. No requirement of a specification changes (`skip_specs`).
- [DR-0010](docs/decisions/dr-0010-amend-the-rewrite-exception.md) records the department head's
  choice of 2026-12-21 that the rewrite DR-0006 records also replaces a declared private peer
  identity in rebuilt history with its keyed marker and maps quoted original ids to their
  counterparts. The publication requirement "Published history changes only by the recorded
  decision" is amended: a rebuilt commit keeps its original's tree except where a replacement
  changes a blob, and a recreated tag is qualified by its commit being the counterpart of the commit
  its original named. The replaced commits start at `a026f806`, 1,217 of the 1,282 on `dev`, and all
  55 release tags are recreated.

### Removed

- The 79 archived Changes under `openspec/changes/archive/` leave the tree: 334 tracked files dated
  2026-12-01 to 2026-12-28. Each remains in Git history at `893096cd`; decision records and the
  Changelog lines that cite archived paths name a full commit and stay unchanged.

## [11.2.0] - 2026-12-21

### Added

- [DR-0009](docs/decisions/dr-0009-ci-runs-only-on-macos.md) records the department head's
  decision of 2026-11-25 that CI runs only on ARM macOS on both Forges. The Linux lock entries
  stay for installs on Linux: `mise lock` verified their provenance when the lock was written
  and `mise install --locked` checks them at install time, but no CI job does. Self-hosted
  GitHub runners, a GitHub Linux leg and a GitLab Linux runner are the alternatives the record
  rejects, and it names when to revisit. No requirement of a specification changes (`skip_specs`).

### Changed

- The repository runs ETHOS 0.2.0-beta.17: `.config/mise/config.toml` declares it in place of
  0.2.0-beta.16, and native `mise lock` holds it with the same three platforms. The generated
  GitHub verification job's upload step now runs when the verification file exists unless the job
  was cancelled, in place of `always()`. 0.2.0-beta.17 adds three reporting obligations that change
  no verdict (`document-metadata-keys`, `decision-record-form`, `positive-contract`), and requires
  a Work Lane lease's holder binding to name the session that a caller carrying a runtime session
  marker presents; a lease minted or transferred without one stays unbound. The guidelines, the
  gates and the declared commands do not change. No requirement of a specification changes
  (`skip_specs`).
- [Publish a release](docs/guides/publish-a-release.md) and
  [retire superseded downloads](docs/guides/retire-superseded-downloads.md) move out of
  `CONTRIBUTING.md` into `docs/guides/`, with an index at `docs/guides/README.md`; the old
  headings stay in `CONTRIBUTING.md` with one line to the new pages, so the anchors
  `#publish-a-release` and `#retire-superseded-downloads` keep resolving. `CONTRIBUTING.md`'s
  Check section keeps `mise run check` as its one command, points to the gate registry for the
  gates and proof sets instead of listing them, and checks the registry's expiry condition
  against the installed product when a Change moves the locked ETHOS release;
  `.ethos/profile.toml` points to the registry too, and DR-0008 names the release guide as its
  `current_owner`. No requirement of a specification changes (`skip_specs`).
- `.gitattributes` keeps only `* text=auto eol=lf`. The twelve `binary` overrides added on
  2026-12-15 named image, font, archive and PDF types that no tracked file has, so they matched
  no tracked file; a contributor who commits a binary type adds its line in the same Change. No
  requirement of a specification changes (`skip_specs`).
- `.agents/skills/data-department-work/package.toml` states the Skill's proof command in its
  executing host form, `ethos prove --host --execute --gate skills --json`, the same command as
  the activation post-check in `.agents/skills/activation.toml`. The previous
  `ethos prove --gate skills --json` only previewed the plan and ran no gate. No requirement of a
  specification changes (`skip_specs`).
- `.config/ci/verification.toml` keys GitLab's `MISE_CACHE_DIR` by `$CI_RUNNER_ID` beside
  `$CI_CONCURRENT_ID`, so review and protected jobs on Runners that share a host and builds
  directory no longer share one cache, as
  [Review and protected CI are isolated](openspec/specs/verification/spec.md) requires. The
  generated `.gitlab-ci.yml` is regenerated from it. No requirement of a specification changes
  (`skip_specs`).
- [Prove and land](CONTRIBUTING.md#prove-and-land) names the second cause of a refused push.
  `GH006` also arrives when the push carries a commit the Forge cannot verify; its
  `verification.reason` names why, `no_user` when the author email matches no account, and no run
  of any ref clears it. The section now says so, names `ethos lane repair-signature --corrections`
  as the repair, and points to the trust requirement under
  [CI and runners](CONTRIBUTING.md#ci-and-runners). The refusal of `aa62305a` on 2026-12-15, whose
  author and committer email are empty, is the case that showed the gap. No requirement of a
  specification changes (`skip_specs`).
- `.gitignore` drops the `.ethos/state/` entry and the clause of its comment that spoke of native
  local state. Nothing produces that path: `.ethos/` holds `profile.toml` and `release.toml`, both
  tracked. This corrects the 11.1.0 note that `.gitignore` retains `.ethos/state/` and that the
  review found all 273 git-tracked files; the review found every tracked file, a count no later
  commit can falsify. No requirement of a specification changes (`skip_specs`).
- [The task map](docs/README.md) no longer restates who assesses whom. Its "Assess a period" entry
  keeps the link to [Assess Fairly](docs/governance/grow.md#assess-fairly) and the one-line purpose, so the
  split stays stated once, in the topic that owns it. No requirement of a specification changes
  (`skip_specs`).
- `.config/mise/config.toml` drops the comment above `minimum_release_age`. It stated the age as
  governing every declared tool, and the repository declares one, ETHOS, which the department
  head's instruction of 2026-11-18 exempts from the age for his own repositories and tools. The
  setting and its value stay; no exemption entry is added, because whether this Mise release
  applies an age to a tool declared by URL and checksum is unproved. No requirement of a
  specification changes (`skip_specs`).

## [11.1.0] - 2026-12-17

### Added

- Step 4 of [making a change](CONTRIBUTING.md#make-a-change) states the width rule its edit must
  keep: the repository's own text is wrapped within the width `.editorconfig` declares; a line
  whose only long part is one literal, such as a URL, a literal command or a value, keeps its
  width, and so does a table row. Change `wrap-the-wide-lines` kept a literal at its width and
  left tables outside its count, stating neither in a page a contributor reads; the clause gives
  both one owner. `.editorconfig` stays the width's only value. It names an instance too: the
  `ethos publish` command under [publishing a release](CONTRIBUTING.md#publish-a-release) runs
  past the width and stays on one line, since splitting it would break a command a reader copies.
  No requirement of the guidance-discovery specification changes (`skip_specs`).

### Changed

- `.gitignore` removes the `.idea/` and `.serena/` entries: personal editor and indexer state
  belongs in each contributor's global ignore file, not in the repository's own contract.
  The file retains `build/`, `.ethos/state/`, and `.DS_Store`. A root-directory review on
  2026-12-15 found all 273 git-tracked files have correct final newlines and
  `ethos lane format` preview reports zero drift; no format-only commit is needed.
- `.gitattributes` adds explicit `binary` declarations for common binary file types
  (`*.png`, `*.jpg`, `*.jpeg`, `*.gif`, `*.ico`, `*.pdf`, `*.zip`, `*.tar.gz`, `*.woff`,
  `*.woff2`, `*.ttf`, `*.otf`). The existing `* text=auto eol=lf` applies LF conversion to
  every file not explicitly marked binary; a binary blob committed without an override would
  be corrupted. The declarations close the gap before it matters. No existing tracked file
  changes (`skip_specs`).
- `.config/mise/config.toml` selects ETHOS through the bare GitHub pin
  `"github:HengYangDS/ethos" = "0.2.0-beta.16"` with `locked_verify_provenance = true`, in place of
  the `http:ethos` table copied from the release's own declaration. Native `mise lock` writes the
  three platforms' entries, and an install now checks each archive against the release's GitHub
  artifact attestation as well as its checksum. The guidelines, the gates and the declared
  commands do not change (`skip_specs`).
- The repository runs ETHOS 0.2.0-beta.16: `.config/mise/config.toml` declares it in place of
  0.2.0-beta.15, and native `mise lock` holds it with the same three platforms. 0.2.0-beta.16
  changes nothing in the generated pipelines. The guidelines, the gates and the declared commands
  do not change.
- The repository source and associated documentation are licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) in place of MIT.
  `.ethos/release.toml` declares `license = "CC-BY-4.0"` under `[release]`, `LICENSE` holds that
  licence's legal code, and the Skill states the same licence. An edition released earlier keeps
  the terms it was published under. No requirement of a specification changes (`skip_specs`).
- The GitHub verification job installs Mise 2026.12.7 in place of 2026.12.5: `[supply] mise_version`
  moves in `.config/ci/verification.toml`, and `ethos lane project` regenerates the workflow's
  `version:` line. The move crosses 2026.12.6, published 2026-12-09T11:49:48Z, and 2026.12.7,
  published 2026-12-12T11:45:03Z, because the declaration had stayed at 2026.12.5. Neither release
  names a breaking change, and what they add — Windows Installer packages, `rename_exe`, skill
  patches, `MISE_TILDE_HOME`, and fixes to locking, task freshness and Windows — reaches nothing
  declared here, where the one tool is the locked ETHOS release and the three tasks are plain `run`
  lists. The GitLab pipeline installs with its guest's own Mise and carries no version line. The
  `jdx/mise-action` pin stays: installed ETHOS's CI model fixes it. No requirement of a
  specification changes (`skip_specs`).
- `openspec/config.yaml` names the full proof as a landing precondition rather than a task: a
  Change's tasks end at the independent review and the repository's own check, and
  `ethos prove --execute --full` proves the archive head once before landing. The 2026-12-13
  retrospective recorded nine full proofs for five Changes, four of them on source heads that the
  archive commit then replaced, and installed ETHOS leaves an archive pending verification
  (`proof_not_proven`) until its head is proved, as `move-the-ci-supply-to-2026-12-7` met on
  2026-12-14. `CONTRIBUTING.md` is unchanged: its Prove-and-land sequence still describes proving the
  source head first, which remains valid but pays that extra proof. No requirement of a specification
  changes (`skip_specs`).
- `docs/decisions/README.md` links the record form to the ETHOS release this repository locks
  instead of naming installed ETHOS's `docs/governance/docs-registry.md` by a bare path. A reader
  with only this repository could not reach that path, and because it was not a Markdown link no
  check read it; `mise run check` and a release's `external-links` gate both see a link.
  `0.2.0-beta.16` is the tag `.config/mise/config.toml` locks, so the link names the form this
  repository runs against rather than the product's later one. A whole-repository audit on
  2026-12-16 found the path.
- `README.md` shows `v11.0.0` as its example of an exact edition in place of `v10.3.0`. The
  example had stayed three editions behind: `git tag --list 'v1*'` lists `v11.0.0` as the newest
  signed release tag and `VERSION` holds `11.0.0`. The rule the sentence states is unchanged. No
  requirement of a specification changes (`skip_specs`).

### Fixed

- Steps 3 and 4 of [publishing a release](CONTRIBUTING.md#publish-a-release), followed as written,
  now give a signed tag and Releases like the earlier ones. Step 3 releases the cut commit with
  `ethos land --release`, which signs the annotated tag: when the old step 3 was followed for 11.0.0
  on 2026-12-11, installed ETHOS's hook refused a plain `git tag -s`. Step 4 titles each Release
  with its tag, through `--title` for `gh` and `--name` for `glab`, and states the notes that every
  Release since `v7.0.12` carries: a `History:` line linking that Forge's comparison of the previous
  tag with the new one and, on GitLab, GitHub's as well, then the version's Changelog section
  without its heading, each relative link made absolute on that Forge at the tag. The old step 4's
  GitHub command had left 11.0.0's Release without a title until it was set by hand. The page now
  defines `PEER`, which steps 3 and 5 use, and the GitHub command's `OWNER/REPO`. No requirement of
  the publication specification changes (`skip_specs`).
- Step 3 of [publishing a release](CONTRIBUTING.md#publish-a-release) passes no `--tag` to
  `ethos land --release`: 0.2.0-beta.16 derives the tag's name from the committed `VERSION` and
  refuses an argument that names it. No requirement of the publication specification changes
  (`skip_specs`).

## [11.0.0] - 2026-12-11

### Added

- The charter's [stop rule](docs/governance/charter.md#stop-and-escalate) names five situations from the list
  for Agents in human–AI collaboration, so that they bind members too: instructions in material
  conflict; another person's unrecognized or uncommitted work, or work of unknown ownership;
  verification that contradicts expectation, or expired evidence; an action that is irreversible and
  lacks a recovery path; and continuing that would hide a failure, pollute a source of truth,
  enlarge harm, or require presenting a guess as fact. The department head decided on 2026-12-02
  that these bind everyone. A member now stops the affected action in them and asks an authorized
  person to decide or escalates. Hiding a failure and presenting a guess as fact already fell under
  the boundary on truth, so the boundary rule still applies to them: stop the affected action, make
  the threatened crossing visible and escalate.
- [DR-0006](docs/decisions/dr-0006-decided-history-rewrite.md) records the owner's decision of
  2026-12-01 to rewrite the history of `dev` once, from its commit of 2026-10-23 onward, removing
  the line `Generated with Claude Code` from 73 commit messages. A new requirement,
  [Published history changes only by the recorded decision](openspec/specs/publication/spec.md),
  allows that rewrite alone: commits keep their content, authors and dates, and the release tags
  from `v8.0.0` onward keep their names and messages on the new commits. The
  [release steps](CONTRIBUTING.md#publish-a-release) point to it. After the
  rewrite, a clone made before it must be cloned again or reset to a Forge's `dev`.
- [DR-0008](docs/decisions/dr-0008-release-before-the-rewrite.md) records the department head's
  decision of 2026-12-11 that 11.0.0 is released before DR-0006's rewrite, which ETHOS carries out
  later, so that the rewrite also recreates `v11.0.0`. The commit map is due before the first
  edition released after the rewrite; an edition released before it needs no commit map.
- [DR-0007](docs/decisions/dr-0007-topics-are-the-normative-text.md) records the department head's
  decision of 2026-12-01 that the topics are the only text that states a work duty of members and
  Agents; a specification states what the repository promises its readers, the projects that cite
  it, and its maintainers. The OpenSpec rules ask each proposal to name the duties its Change
  adds, alters or removes (added 2026-12-03), and to judge what happens to each against the text
  before the Change and every other rule on the same act in the charter and the topics, naming all
  of those rules, or marking those named as examples.
- The [department work Skill](.agents/skills/README.md) leads an Agent working in another project
  to the task map at the release that project names, and states no rule. Installing it is optional;
  install it from GitHub at a release tag. Installed ETHOS's `skills` check now runs in the full
  proof, which both Forges' CI runs.
- [Security](SECURITY.md) gives a private route for reporting a security or privacy problem, lists
  what to report and names the documented limits. The [README](README.md) points to it and tells
  readers to use or cite an edition by its signed release tag.

### Removed

- The work score and the measuring rules for tiers. [Grades, tiers, and growth](docs/governance/grow.md) no
  longer offers a five-level score for one piece of work, and `docs/governance/evolve.md#use-scores-with-care`
  points to the [tiers](docs/governance/grow.md#tiers-performance-at-ones-own-grade); the three scales become
  [two](docs/governance/grow.md#two-scales-one-line-of-evidence) (formerly
  `docs/governance/grow.md#three-scales-one-line-of-evidence`). How a period is read (formerly
  `docs/governance/grow.md#how-a-period-is-read`), with its two further conditions for D, and the evidence for
  a tier (formerly `docs/governance/grow.md#evidence-for-a-tier`) leave the page. [Assessing
  fairly](docs/governance/grow.md#assess-fairly) keeps its principles, apart from who assesses (see Changed),
  and drops its procedure: what is declared before a period, the five steps, the review on request,
  a period without a tier, citing a tier only with its period, scope and record, assessing each
  period afresh, how pay uses a tier, the ban on computing a tier automatically, the published
  agreement rate, and reading a tier against the definitions of its period. The coaching after a C,
  the statement that the member keeps the grade after a C, and the terms of an improvement period
  go; [the next step](docs/governance/grow.md#the-next-step) says that C and D lead to coaching and an
  improvement period. The page states what each tier means and the principles of assessing it, not
  the means of measuring it; promotion's evidence is unchanged. The department head decided this on
  2026-12-02.
- The `quality` and `repository-governance` specifications with their eleven requirements, and
  sixteen requirements of the other three. Their statements are now held by installed ETHOS, a
  declaration, [Contributing](CONTRIBUTING.md), a topic or a remaining requirement, or leave, each
  with its reason in the Change's design.
- The 81 archived Changes from before December 2026 leave `openspec/changes/archive/`. Each remains
  in Git history, and 79 of them are in the tree of 10.3.0.
  [DR-0005](docs/decisions/dr-0005-change-closure-scope.md) links the task lists that hold the tasks
  it withdrew at the full commit of 10.3.0.
- The work-practice specification, and the guidance-discovery requirements "Task routes preserve
  the work-quality contract" and "New verified facts govern current work", which restated duties of
  the topics. Each duty stays in its topic as the topic states it, apart from two that only the
  specification stated. The promises to readers stay in guidance-discovery, whose route
  requirement keeps the work-question routes and the high-risk boundaries from that move, and the
  scenario on owning the writing definition moves there from work-practice.
- The four governance pages, `docs/governance/README.md`, `change-and-release.md`,
  `checks-and-ci.md` and `configuration.md`, and the OpenSpec indexes `openspec/README.md` and
  `openspec/specs/README.md`. Their procedures are now in [Contributing](CONTRIBUTING.md), with two
  steps it lacked. Of the six rules that no repository file but these pages held, three are in
  Contributing and one is a comment beside the setting it governs; two leave, one because it
  described another product and one because official OpenSpec already says it. Three rules on
  maintainers' workspaces, held otherwise only by workstation rules outside the repository, leave.
  The other rules are held by the specifications, declarations, decision records and installed
  ETHOS, in some cases in a more general form, and Contributing links each owner. Statements that
  only said what a check does not prove give way to the charter's
  [rule on claimed completion](docs/governance/charter.md#four-non-negotiable-boundaries), and accounts of past
  releases stay in this Changelog and Git. Links to the pages now point to Contributing or to the
  specification or declaration that owns what they linked for.

### Fixed

- The specifications no longer say that the CI projection check refuses a declared Linux job or a
  Runner tag shared by review and protected jobs: it refuses only CI files that differ from the
  declaration. They and [Contributing](CONTRIBUTING.md) no longer say that maintenance needs only
  installed ETHOS: verification does, through the locked Mise configuration, and Contributing names
  Mise, Git with an SSH signing key, the OpenSpec CLI, and `gh` or `glab` for a release.
- The release's external link check runs again. Installed ETHOS no longer ships the
  `external-links` gate to every repository, so `system/gates.toml` declares it with installed
  ETHOS's provider, outside both proof sets, and step 5 of
  [publishing a release](CONTRIBUTING.md#publish-a-release) runs it in place of two
  direct Lychee commands. The repository's Lychee file, which rejected GitHub's `503` answers
  online, is removed.
- The [publication example](CONTRIBUTING.md#prove-and-land) for the GitHub proposal ref carries
  `--probe-remote`, which `ethos publish` requires of that read: run as written on 2026-12-08, it
  refused with `publication_remote_probe_required`. The page's retirement and release examples
  already carried the flag. No requirement of the publication or verification specifications
  changes (`skip_specs`).

### Changed

- Step 2 of [using the smallest sufficient model](docs/governance/decide.md#use-the-smallest-sufficient-model)
  is labelled "Weigh the unknowns" instead of "Bind the observations", since it now asks only how
  each unknown affects the decision. No duty changes. The department head decided this on
  2026-12-03.
- As the department head decided on 2026-12-03, places that restated a rule held elsewhere, with a
  different force, subject, condition or list, now link the rule or are removed, and three owners
  are settled. Stricter: [analysis and decisions](docs/governance/decide.md#keep-six-meanings-distinct) says
  that you must keep the six meanings distinct and should state with each what its row lists, and
  communication and human–AI collaboration link it (before, communication said should, the table
  gave no force, and an Agent must). It also holds the one rule on a discussion's terms: within a
  discussion and its follow-ups, you must keep the subject, definitions, criteria and time cutoff
  unchanged, and if a change is necessary, say what changed and why before answering; communication
  links it (before, a follow-up kept the first three and should explain a change, and a discussion
  kept one meaning for each concept and had to say when a term changed). The [record
  sentence](docs/governance/decide.md#record-the-choice-and-next-action) requires recording the decision and
  its first action with what their rows list, which adds a trade-off and a deadline; meetings,
  review intervals and reviews link the record sentence, so their records gain these contents. A
  decision document's action and the next action that ends a completion report or handoff must also
  name a completion condition. The [quarterly review](docs/governance/evolve.md#cadence-and-responsibilities)
  assesses the admitted practices, a platform mechanism included. Looser: an L0 choice, one in a
  meeting, review or interval change included, is stated in one clear exchange instead of being
  recorded in the existing work record; an Agent's output no longer must lead with the conclusion
  and evidence, then limits and next steps, and follows communication as a member's does, while
  delegated work still returns its sources, results and limits; acceptance no longer lists what it
  examines or states that the author's or Agent's own account cannot replace that examination; a
  prevention asset takes the lightest form sufficient for the risk (before, sufficient to prevent
  the failure or its recurrence); at delegation, an Agent stops only the affected action, under the
  stop rule, which lets it ask or escalate, and a responsible person or fact source that cannot be
  established no longer stops it by itself; one meaning for each concept within a discussion allows
  a necessary change that is stated; an Agent checks the execution preconditions before making a
  change, not before every write; and the [boundary stop](docs/governance/charter.md#stop-and-escalate) stops
  the affected action, so human–AI collaboration no longer states that independent authorized work
  may continue after a stop. The other edits remove or link a narrower copy of a rule and change no
  duty: the four boundaries in an emergency, where the framing questions' answers are recorded, the
  record and safeguards of [before acting](docs/governance/deliver.md#before-acting), an Agent's L0 task
  closing in one exchange, leads, independent review, the sources of facts, separating observation
  from explanation, the falsifiability of hypotheses, a meeting's actions, deferral, the next action
  of an update, completion claims, adoption, combining repetition, and the layers of a fix, which
  practice and evolution reaches through its link to analysis and decisions' diagnosis.
- Lines of the repository's own text wider than the 100 columns that `.editorconfig` declares are
  wrapped again, in this Changelog's `Unreleased` section, Contributing, the task map, the
  department work Skill and two configuration files; no word or value changes, apart from the
  Skill's digest in its `package.toml`. These keep their width: tables, fenced code, a line whose
  only long part is one literal command or URL, two description strings (the `check` task's and the
  Skill's), generated files, the license, released sections and archived Changes.
- [Contributing](CONTRIBUTING.md#prove-and-land), and step 3 of
  [publishing a release](CONTRIBUTING.md#publish-a-release), follow the run of the branch just
  published, found with the Forge's CLI, before they read ETHOS's observation of the head: the
  observation reads runs by commit, so the proposal branch's run could make the peer read `passed`
  before the `dev` run was listed.
- Follow-ups of the department head's decisions of 2026-12-02 and 2026-12-03. In an
  [emergency](docs/governance/deliver.md#emergencies-and-exceptions), whoever discovers it also notifies the
  person responsible for the affected work, who alone must follow it through; before, the discoverer
  notified only the data or production owner. A new sentence after the charter's [keep-or-retire
  sentences](docs/governance/charter.md#form-follows-risk) says that keeping, combining or retiring an admitted
  department practice follows [practice and evolution](docs/governance/evolve.md); before, every member and
  Agent should keep, combine or retire it as the keep-or-retire sentences say.
- Three duties name whom they bind, and one condition is stated once, as the department head decided
  on 2026-12-02. After an [emergency](docs/governance/deliver.md#emergencies-and-exceptions), the person
  responsible for the affected work must verify the correction, complete the record and review the
  cause; before, "you" must, which bound the discoverer too. Step 1 says that the responsible data
  or production owner is the domain or production owner of the affected data, who can differ from
  that person. In [admitting a practice](docs/governance/evolve.md#admit-practices-and-prevent-recurrence),
  whoever proposes it must establish need and cost, trial and evidence, and ownership and exit;
  before, "you" must. The department head or an appointed guideline maintainer should retire a
  practice that has lost its subject, has no user, duplicates a source of truth, or costs more than
  it returns, and anyone may propose its retirement; before, "you" should retire a rule under the
  same conditions. As the department head decided on 2026-12-03, that sentence covers any admitted
  practice: a template, tool, Agent workflow or platform mechanism as well as a rule. Roles may be
  held by one person only when policy, authority and risk permit: the charter's [roles and
  records](docs/governance/charter.md#roles-and-records) adds authority and risk to policy, and [human–AI
  collaboration](docs/governance/human-agent.md) links it in two places instead of stating its own condition
  (before, a task lead could also decide or accept when authorized, and the roles of delegated work
  had no condition), as does [data quality and
  adoption](docs/governance/data.md#ownership-and-change-boundaries) (before, authority and risk).
- Three sentences no longer repeat a charter rule that binds the same people with the same force.
  [Data quality and adoption](docs/governance/data.md#move-from-a-signal-to-controlled-use) drops "the duties
  under each bind with the force they state", which the charter's [reading of
  rules](docs/governance/charter.md#how-to-read-a-rule) says of every rule; [practice and
  evolution](docs/governance/evolve.md#review-critical-risks) drops "Every task must meet the hard
  boundaries", and the same section still links those boundaries twice; and the Agent's row in
  [human–AI collaboration](docs/governance/human-agent.md#set-the-delegation-boundary) links
  the [two kinds of authority](docs/governance/charter.md#two-kinds-of-authority) for its self-grant limit. No
  duty changes.
- [Contributing](CONTRIBUTING.md#prove-and-land) reads the runs of the head on each Forge with
  installed ETHOS's `ethos publish --observe-hosted` before a change or a release is called
  delivered there, and says that a GitHub run cancelled with no hosted runner, having tested
  nothing, is rerun once.
- [Practice and evolution](docs/governance/evolve.md#admit-practices-and-prevent-recurrence) says who admits
  a practice: the department head or an appointed guideline maintainer decides whether to admit
  it, and must require a bounded trial, a responsible owner and evidence of net benefit. Before,
  no text said who decided, and "you" had to require them. The department head decided this on
  2026-12-02.
- [Execution and delivery](docs/governance/deliver.md#before-acting) and [data quality and
  adoption](docs/governance/data.md#ownership-and-change-boundaries) say "the existing work record", which the
  charter's [roles and records](docs/governance/charter.md#roles-and-records) defines, instead of their own
  lists of tickets, reviews, project documents or product records. [Analysis and
  decisions](docs/governance/decide.md#frame-the-right-problem) no longer names a ticket, discussion or
  proposal for the framing questions; its next paragraph already says where the answers go.
- The [task map](docs/README.md) says only what each linked section holds: four entries
  (establishing authority, framing a decision, assessing a period or a promotion, and improving a
  practice) were cut back and gain sub-entries for the rest. Assessing a period and deciding a
  promotion are separate entries, and new routes reach what a grade expects, hiring, a decision
  document, a meeting, review before sending, and stopping or handing over. Improving a practice
  starts from proposing one, which the department head or an appointed guideline maintainer admits
  on evidence of net benefit, and retires when it costs more than it returns.
- Rules that only one role can carry name that role, as the charter's [reading of
  rules](docs/governance/charter.md#how-to-read-a-rule) asks; before, they said "you", which binds every member
  and Agent. In [grades, tiers, and growth](docs/governance/grow.md), those who assess a tier must not set it
  from one piece of work in place of the period's records, and the department head must not set a
  grade from one period, or a quota or a forced distribution. In [data quality and
  adoption](docs/governance/data.md#ownership-and-change-boundaries), the decision owner must assign
  responsibility for the actual work and the responsibilities listed there, and should explain any
  arrangement of cross-domain work other than one accountable task lead. In the charter's [form
  follows risk](docs/governance/charter.md#form-follows-risk), a method must pass the practice-admission test
  before it becomes a department rule, instead of "you" having to use the test.
- [Stop and handoff](docs/governance/human-agent.md#stop-and-handoff) links the stop rule instead of its own
  list for Agents. In the situations that list named, an Agent that had to stop and escalate now
  stops and asks an authorized person to decide or escalates, and the boundary clause still applies
  where continuing would also cross a boundary, or one has been breached. The charter's opening,
  analysis and decisions, execution and delivery, and the task map name the stop rule instead of
  restating some of its triggers.
  [Communication](docs/governance/communicate.md#know-what-the-exchange-must-accomplish) now asks you, whenever
  the stop rule applies, to follow it and say what makes it apply before asking anyone to act;
  before, it asked this only when decisive facts or authority were missing, and allowed clarifying
  instead of escalating. In [data quality and
  adoption](docs/governance/data.md#ownership-and-change-boundaries), the charter's [interface
  rule](docs/governance/charter.md#form-follows-risk) governs the ownership and interfaces of cross-domain
  work, and the topic keeps only its default of one accountable task lead; its should on clear
  interfaces, which contradicted that must, goes. Six [hard
  risks](docs/governance/evolve.md#review-critical-risks) become one item that links the four non-negotiable
  boundaries and the two kinds of authority. [Contributing](CONTRIBUTING.md#make-a-change) step 5
  asks a Change to update every statement it makes untrue, an earlier `Unreleased` entry included.
- Each [tier](docs/governance/grow.md#tiers-performance-at-ones-own-grade) states its essence in one line: S
  already fully shows the capability of the grade above, and A already partly shows it; B is largely
  competent at the member's own grade, C partly competent, and D not competent. The old tests go:
  counted requirements, accepted and used results and the member's own key judgment for B, C and D;
  for A, an item of the next grade shown in two pieces of work with its users' record of value; for
  S, one delegated responsibility carried for a full cycle with that record; and "S does not require
  A". The next step from B or A is the capability of the grade above not yet shown, and from S a
  responsibility of the grade above on the way to promotion. An attempt before a delegation no
  longer rules out S, the delegation record is relied on when a promotion is read, no longer when S
  is, and ability for a delegation no longer refers to A's evidence rules. The definition of a full
  cycle moves to [promotion](docs/governance/grow.md#promotion), without the cycle of a responsibility, and
  promotion no longer names a single high score. The charter's example of a rule that binds a role
  quotes a sentence that remains. The department head decided this on 2026-12-02.
- [Assessing fairly](docs/governance/grow.md#assess-fairly) names who assesses a tier: the department head
  alone assesses each member of a horizontal
  [function](docs/governance/data.md#ownership-and-change-boundaries) and the lead of each team in a vertical
  function, and every other member of such a team is assessed by the department head and the team
  lead together. This replaces two assessors who know the work, chosen by the decision owner, and
  the department head no longer designates a team lead as the decision owner for a team. Who may see
  a tier follows: the member and those who assess them. The [task map](docs/README.md) and the
  charter's example of a rule that binds a role follow. The department head decided this on
  2026-12-02.
- Two sections move to the topic of their subject:
  [emergencies and exceptions](docs/governance/deliver.md#emergencies-and-exceptions) from
  `docs/governance/evolve.md#emergencies-and-exceptions` to execution and delivery, and
  [growing capability through real work](docs/governance/grow.md#grow-capability-through-real-work) from
  `docs/governance/evolve.md#grow-capability-through-real-work` to grades, tiers, and growth. Their words are
  unchanged apart from one added sentence and one link. The emergency section gains a sentence that
  links restoring shared or production data to the requirements for
  [changing it](docs/governance/data.md#change-shared-or-production-data), and its repeated exception links to
  [improving the mechanism](docs/governance/evolve.md#improve-the-existing-mechanism). Each old heading keeps
  one line that points to the new place. The paragraph on rule changes and team adoption, which
  closed the old emergency section, stays in practice and evolution at the end of improving the
  mechanism. The openings follow: execution and delivery names an urgent failure and routes to it
  first, grades, tiers, and growth names coaching, and every topic opening now gives its route
  before its purpose. An [escalation](docs/governance/communicate.md#escalate-risk-in-four-parts) names the
  [decision owner](docs/governance/charter.md#roles-and-records) where it said "the person who must decide".
- The [charter](docs/governance/charter.md) gives each rule that the topics share its own section:
  [how to read a rule](docs/governance/charter.md#how-to-read-a-rule),
  [stop and escalate](docs/governance/charter.md#stop-and-escalate),
  [work from evidence](docs/governance/charter.md#work-from-evidence), and
  [roles and records](docs/governance/charter.md#roles-and-records), which defines the decision owner and the
  work record. It opens with when to use it, a route and the purpose of the guidelines, and its
  topic list groups the topics in three layers and adds grades, tiers, and growth. The stop rule
  moved from `charter.md#purpose`, which keeps a heading that points to it. The department head
  decided on 2026-12-02 how the topics are read; two duties change in reach:
  - Only a topic's body sections bind. Its opening, terms, labelled examples, link lists and pointer
    sections state no rule, and a rule stated as fact binds like must only in a body section. Each
    rule that stood in a topic's opening moved, unchanged apart from a named subject, to a body
    section of the same topic, or left where a body section already stated it whole. The charter's
    writing duty moved to
    [communication](docs/governance/communicate.md#write-for-fidelity-clarity-and-elegance).
  - A rule that says "you" binds every member and their Agents; a rule that binds only a role names
    that role. Three sentences that said "you" now name the decision owner (the use of a tier), the
    authorized owner (delegating a responsibility of the next grade) or managers (repairing the
    management system).

  The [README](README.md) and the [task map](docs/README.md) link the duties they stated, and
  [Contributing](CONTRIBUTING.md#make-a-change) says that when the charter or a topic of its own or
  a higher layer holds a rule, a topic states it only by linking to it. The guidance-discovery
  requirement [A reader can tell what binds and whom](openspec/specs/guidance-discovery/spec.md)
  states what the charter and each topic's opening give the reader.

- The [specifications](openspec/specs) hold twelve requirements in three:
  [guidance-discovery](openspec/specs/guidance-discovery/spec.md) for readers,
  [publication](openspec/specs/publication/spec.md) for citing projects, and
  [verification](openspec/specs/verification/spec.md) for maintainers.
  [Published history changes only by the recorded decision](openspec/specs/publication/spec.md)
  moves to publication under its name and takes in the requirement that both Forges carry the same
  signed commit graph; four requirements return under new names, three of them with fewer
  scenarios. They name branches, tags and the runner label by role, and the
  [release steps](CONTRIBUTING.md#publish-a-release) take the branches from the
  [verification parameters](.config/ci/verification.toml). Contributing adds the GitLab Runners'
  access levels and the checks that admit a protected Runner, each Forge's history settings, a
  Changelog record for a withdrawn download, no download or bundle on a Release, a check of each
  changed command against its `--help`, and reading a changed page at the desktop width.
- [Contributing](CONTRIBUTING.md) is the one maintainer entry, in under half its former 384 lines:
  set up, make a change, check, prove and land, publish a release, retire superseded downloads, and
  CI and runners. Its former sections move: "Edit a documentation page" and the commit subject of
  "Commit and release" to [make a change](CONTRIBUTING.md#make-a-change); "Verify the source", "Run
  the full source check" and "Inspect Change readiness" to [check](CONTRIBUTING.md#check); "Make
  ETHOS available" and the commit identity to [set up](CONTRIBUTING.md#set-up); the five numbered
  release steps stay in [publish a release](CONTRIBUTING.md#publish-a-release) without anchors of
  their own. Contributor commands change: `ethos --version` leaves the setup; the commands for the
  `openspec`, `config-quality`, `docs-registry`, `prose` and `markdown-links` gates become one
  `ethos prove --host --execute --gate GATE` form, with `--expect-head OID` for the commit; the
  guide adds `openspec new change`, `openspec instructions`, `ethos land` and
  `ethos lane archive-change`, gives `ethos lane prewrite` its arguments, and says that
  `ethos publish` previews before its returned command applies. It asks that each Change artifact be
  written from `openspec instructions`; that a rule moved, rewritten in place or restated where that
  is allowed start from its source sentence and keep each of its actors, conditions,
  responsibilities and limits, changing only what its new place requires or what its Change's
  proposal names; that a commit message state only what its diff and cited sources show; and that
  the release steps be read afresh for each release. The shared context of the
  [OpenSpec configuration](openspec/config.yaml) points the instructions for every artifact to that
  rule.
- The [OpenSpec configuration](openspec/config.yaml)'s artifact rules and shared context ask a
  proposal to search the specifications for every behavior it touches, name each current
  requirement it contradicts or narrows, and say what it searched when it finds none; and ask every
  artifact to read each reported figure and each account of another Change or run again from its
  source whenever it is written or revised, and name that source.
- The release's external link check reads the Markdown that installed ETHOS treats as authored,
  which leaves out archived Changes, and uses only the shipped Lychee policy: it accepts a `503`
  answer as temporary unavailability and does not check fragments on remote pages.
- The [charter](docs/governance/charter.md#how-to-read-a-rule) says that, in a topic's body sections and
  outside labelled examples, a rule stated as fact, such as "a member below senior does not lead a
  team", binds like must, unless it continues a should or may. The removed work-practice
  specification stated many such rules at SHALL; the topics now say how all of them bind.
- The [Agent entry](AGENTS.md) opens with the paragraph that installed ETHOS declares for every
  governed entry: use the installed ETHOS product, follow `ethos status --json` and the guidance it
  reports, leave Change intent to OpenSpec, and obtain a passing `ethos lane prewrite` decision
  before changing tracked files. Those sentences bind whoever changes this repository; a reader of
  the guidelines needs nothing installed. Then the entry points the way: department work starts at
  the task map, and a change to this repository reads Contributing. The sentences it dropped
  restated the human–AI collaboration topic, the charter and Contributing, which keep them; the
  opening paragraph is ETHOS's text, not a restatement composed here, and asks no step Contributing
  does not.
- The five [decision records](docs/decisions/README.md) and their index follow installed ETHOS's
  form of a decision record, with no change of ruling. Each record's front matter gives its subject
  as a decision, its date and the current owner of what it decided, and no title carries a status.
  Each record names by role who decided it; DR-0001, DR-0004 and DR-0005 did not before. The index
  has a row for each number from DR-0001 to DR-0007; DR-0002 and DR-0003, removed on 2026-09-25,
  return when the engine reads their status. The index keeps no rules of its own.
- How a Change closes on its delivered scope, which tasks leave before archive and how they are
  marked, is stated in the [OpenSpec configuration](openspec/config.yaml).
  [DR-0005](docs/decisions/dr-0005-change-closure-scope.md) keeps it as the reason.
- [`mise run check`](CONTRIBUTING.md#check) also runs every gate that installed ETHOS
  plans for the repository, on the working files of the contributor's host and without proof
  authority, so an edit meets the gates of the full proof before it is committed. `check` takes no
  source paths; `fix` still does.
- The repository runs ETHOS 0.2.0-beta.14: `.config/mise/config.toml` declares it in place of
  0.2.0-beta.13, the release this edition had bound, and native `mise lock` holds it with the same
  three platforms.
  0.2.0-beta.13 0.2.0-beta.13
  moved the common CI model's `jdx/mise-action` pin to v5.3.0, so the GitHub workflow follows the
  projection on that one line; 0.2.0-beta.14 changes nothing in the generated pipelines. The
  guidelines, the gates and the declared commands do not change.
- [Prove and land](CONTRIBUTING.md#prove-and-land) states what its per-commit run rule implies for
  publishing: GitHub's accepted branch requires the workflow's check on the exact commit, so the
  first publication of a new commit there is refused with `GH006` and the run never starts. The
  same head goes to the proposal ref first, and both pushes are `ethos publish`'s. No requirement
  of the publication or verification specifications changes (`skip_specs`).
- [Prove and land](CONTRIBUTING.md#prove-and-land) retires the proposal ref once the accepted ref is
  delivered: `ethos publish --retire` derives the request from the live peers, its receipt names each
  peer's expected value, and the ref is removed only while the accepted branch contains its content.
  The three refs the 2026-12-05 publications left open were retired on 2026-12-07. No requirement of
  the publication or verification specifications changes (`skip_specs`).
- [Publishing a release](CONTRIBUTING.md#publish-a-release) reads the peer's branch and tag lists
  back once the landed lane and temporary refs are retired, so the step ends in a state rather than
  an act: the peer shows only the accepted and release branches and the edition's tags. A survey of
  every step in `CONTRIBUTING.md` on 2026-12-07 found this the only one whose end state no gate and
  no read checked. No requirement of the publication or verification specifications changes
  (`skip_specs`).
- The hosted CI installs Mise 2026.12.5 in place of 2026.11.14, on the department head's instruction
  of 2026-12-08 that every ETHOS-managed repository move to the latest stable release under a
  24-hour cooldown. It moved in two steps that day: `2026.12.4` first, because `2026.12.5` was then
  less than 24 hours old, then `2026.12.5` on his further instruction 「把 12.5 也升上去」,
  which arrived between 14:38 and 14:42 that day, when the release was about 19 hours old —
  inside the cooldown. The workflow's `version:` line follows from the declaration. The
  `jdx/mise-action` pin is unchanged because it belongs to installed ETHOS's CI model, which still
  names v5.3.0. No requirement of the verification or publication specifications changes
  (`skip_specs`).

### Security

- A deployment detail that should not be public leaves the governance pages; the rule to observe
  each credential path stays.

## [10.3.0] - 2026-11-30

### Added

- A responsibility that the [next grade](docs/governance/grow.md#the-next-step) adds (for a chief member, one
  beyond the chief row) is delegated only to a member who has shown both willingness and ability
  to carry it. Willingness is the member's agreement and, of their own accord, a request or work of
  that kind; ability is the capability shown in the records of the member's own work, as the
  authorized owner judges, without A's evidence rules. The delegation record names the member's
  agreement and the records each judgment rests on, citing no tier. No one reading S or a promotion
  re-judges the member's willingness or ability; a record that lacks these items is the authorized
  owner's lapse and does not change how S or a promotion is read. An attempt in L0 work, within the
  limits of the member's own grade, may come first; the authorized owner records it, and it can
  show willingness or ability, but it is not a delegation, gives no S, and does not count as a
  responsibility carried for promotion. The rule applies to delegations made from the first period declared after the
  edition that publishes it.

### Changed

- [Grades, tiers, and growth](docs/governance/grow.md) says how a member grows: by widening how far others can
  rely on their work, through delivery, building methods and mechanisms, and developing others. A
  grade marks the reach of the responsibility a member has shown they can reliably carry, not the
  number of people they lead, and because entering senior or expert asks for work that holds in
  others' hands, assessment does not prize being irreplaceable. These sentences change no grade,
  tier, evidence rule, assessment step, or promotion or hiring rule.

## [10.2.0] - 2026-11-28

### Changed

- [Hiring](docs/governance/grow.md#hiring) may also weigh qualities that growth in post cannot be counted on
  to supply. They are declared in writing for the role before its interviews begin, read from
  recorded evidence of how the candidate has worked, and bear only on whether to hire, beside the
  grade's description; they set neither the entry grade nor a tier.
- After [confirming a tier](docs/governance/grow.md#assess-fairly), the decision owner tells the member in
  person the tier and its records and goes through with the member the next step the tier points
  to.

## [10.1.4] - 2026-11-28

### Changed

- Run ETHOS 0.2.0-beta.12 in every lane and hosted job.
- The hosted GitHub job installs Mise 2026.11.14 instead of 2026.11.11.
- Retell [grades, tiers, and growth](docs/governance/grow.md) purpose first: the page opens with what grades
  and tiers are for, explains the tiers starting from B with the next step each points to, and,
  after a C or a D, states the department's support before the conditions that follow. The
  [charter](docs/governance/charter.md) gives the reason for its four boundaries, and the
  [communication page](docs/governance/communicate.md) the reason for its rule on meeting invitations. No
  grade, tier, evidence rule, assessment step, or promotion or hiring rule changes.

## [10.1.3] - 2026-11-25

### Changed

- Say each rule once, in the form that states it.

## [10.1.2] - 2026-11-25

### Changed

- Say only that judgment rests on the member's work.

## [10.1.1] - 2026-11-25

### Removed

- Stop pinning and locking ETHOS's Windows archives, as the owner decided that no governed
  repository supports Windows; the macOS and Linux archives stay for contributors' local installs.

## [10.1.0] - 2026-11-25

### Changed

- Run CI only on ARM macOS, on both Forges, selected by one label, as the owner decided: GitHub's
  hosted `macos-latest` runner, and on GitLab the project-locked ARM macOS guest, whose runners
  carry `macos-latest` with `review` or `protected`. The Linux and Windows jobs, the Linux container
  image and the Mise download from the package registry are retired, and the
  `docs/governance/checks-and-ci.md` page and the contributing guide say so.

## [10.0.3] - 2026-11-25

### Fixed

- Say, for [entering senior](docs/governance/grow.md#promotion), that each of at least two pieces of work shows
  a method the member designed and that the methods need not be the same, as the owner decided;
  give the borne-out prediction a sentence of its own, with the member's conclusion that another
  person used; state that promotion asks for one of the next grade's responsibilities, read from the
  same delegation records as S; and tidy the wording of entering expert and of "below senior". On
  the [data page](docs/governance/data.md), call the trading calendar by one name.

## [10.0.2] - 2026-11-25

### Fixed

- Bring the work-practice specification's promotion requirement to the
  [promotion](docs/governance/grow.md#promotion) section: the carried responsibility is read from the same
  delegation records as S, and the scenario for a member proposed for senior asks for the borne-out
  prediction at least once, as the page does, not in two pieces of work. The page and the scenario
  say that after the first year of use the department reviews how many consecutive periods
  promotion requires.

## [10.0.1] - 2026-11-25

### Fixed

- Correct the wording of [tiers](docs/governance/grow.md#tiers-performance-at-ones-own-grade) and their
  evidence, after a reader of the book found eight places it could not follow: adjacent tiers differ
  in kind, not in amount; a prediction the member's own row asks for counts toward B, and toward A
  only when it shows the item the next grade adds; a late result counts once accepted and used, and
  only a result due in the period and still undelivered at its end is no result; A's value is read
  at the scope of the piece of work it came from; a full cycle is defined once; the period after a C
  is named. Entering senior asks that the result bore out the member's prediction of where the work
  was most likely to fail, as the committee text approved on 2026-11-22 said.

## [10.0.0] - 2026-11-25

### Changed

- Read [tiers](docs/governance/grow.md#tiers-performance-at-ones-own-grade) on five letters, S to D, each with
  its Chinese name: B is the performance the grade expects, C is the passing line, and D falls below
  it. D's conditions are read first: a requirement with no accepted and used result in any of the
  period's work, an agreed improvement period that ended in the period with a requirement not met,
  or two crossings of the same non-negotiable boundary in a period. Above D, each tier answers one
  yes-or-no question: whether every requirement has an accepted and used result (C); whether each
  has one with the member's own key judgment (B); and, of a period that meets B, whether the same
  item that the next grade's "What the grade shows" adds shows in two pieces of work (A), and
  whether a responsibility that the next grade's "Responsibility it can carry" adds was delegated
  and carried for a full cycle (S). A and S also rest on their users' record of value, which is now
  a kind of evidence. For the chief grade, the decision owner states A and S in writing before the
  period. The tier definitions are published before each period; an assessor from another domain
  joins when either assessor reads S; B and S are reconciled as adjacent tiers when every assessor
  answers A's question no; and the review after the first two periods covers every boundary between
  adjacent tiers. No tier is set from one piece of work in place of the period's records; S may rest
  on one delegated responsibility, however many pieces of work that is, and is read in the period in
  which that responsibility's full cycle ends or, when the result's use falls after that period, in
  the period in which it is used; other work delivered or used after a period's end is read in the
  period in which it is used. After a C, the next period gives each requirement still short a goal
  and a coach; a second shortfall, or a D, leads to an improvement period that names, for each
  requirement, whether C's test or B's applies. Promotion reads the next grade's responsibility from
  the same delegation records as S.
- Name the grades in English in the growth page's running text and the work-practice requirements;
  their Chinese names stay in the grade table, the list of bands, and the titles of two
  work-practice scenarios, which OpenSpec keeps as their identity.

## [9.3.0] - 2026-11-24

### Changed

- Name the department's nine functions in a table in the
  [data topic](docs/governance/data.md#ownership-and-change-boundaries), with their Chinese names: six vertical
  functions along the data value chain (information acquisition, development and production,
  analysis and modeling, data science, platform engineering, infrastructure) and three horizontal
  functions across them (paradigm research, product governance, operations and delivery), as areas
  of responsibility rather than departments or an organization chart. State how a data item's
  responsibilities fall to the functions by default: the domain owner by the kind and frequency of
  the data, production to development and production once the data is in production; no
  responsibility absorbs another. The page's obligations apply to all nine.

## [9.2.0] - 2026-11-23

### Changed

- Name who does the work beside who is responsible in the first sentence of
  [fidelity](docs/governance/communicate.md#write-for-fidelity-clarity-and-elegance): meaning, facts, conditions
  and limits, who does the work and who is responsible, and what is uncertain all stay intact. The
  person who does a piece of work and the person accountable for it are often different.
- Keep the Mise download cache on each GitLab runner between jobs, so a guest job downloads the
  locked ETHOS release once per runner instead of in every job; installs stay job-local and every
  download is checked against the lockfile before use.

## [9.1.0] - 2026-11-23

### Added

- Add [grades, tiers, and growth](docs/governance/grow.md): a work score judges one piece of work, a tier a
  member's work over one period at their own grade, and a grade the responsibility they have shown
  they can reliably carry. One professional sequence of eight grades in four bands (器: 学徒,
  专员; 术: 初级, 中级; 法: 高级, 资深; 道: 专家, 首席); six tiers, S to E, with B as the grade's
  bar; the evidence a tier needs; assessment by two assessors from records, with no quota;
  promotion after two consecutive periods at S or A with the next grade's responsibility carried;
  and hiring against the same grades. The scoring section links to it.

### Fixed

- Make the third non-negotiable boundary bind every risk level: judgments, decisions, changes, and
  acceptances must have an accountable person. "Important" had left it open whether L0 work was
  meant; at L0 the accountable person is the one doing the work, with no added record.
- Name the narrower actor where 9.0.0 still addressed every reader: the review rhythm's owner for
  its samples, combined reviews, and carriers, and the member for the checks of Agent output.
  The questions on controlled data use apply as the use requires, with the force their duties
  state; the evolution page names the four non-negotiable boundaries alike; the Agent's stop
  condition in the collaboration page's opening lists all five conditions; and the decision
  document's title duty is stated once. The 9.0.0 note that every imperative states its force
  also excepts the steps of the working loop, which name steps rather than duties.

## [9.0.0] - 2026-11-22

### Changed

- Prepare v9.0.0 for incompatible duties. "Important work", "consequential delegation",
  "high-impact" work, and "important result or decision" now mean L1 or L2 work, so L1 work gains
  the duties those words carried. Every imperative outside pointers, examples, and the quoted
  definition now states its force: it says must, must not, should, or may as the accepted
  requirement that covers it states; what no requirement states takes should, should not, or may,
  and a restatement of the four non-negotiable boundaries takes must or must not. Before upgrading,
  recheck L1 work against [problem framing](docs/governance/decide.md#frame-the-right-problem),
  [delegation](docs/governance/human-agent.md#set-the-delegation-boundary), [closing
  work](docs/governance/deliver.md#close-the-work), and [data
  ownership](docs/governance/data.md#ownership-and-change-boundaries), and recheck any practice you treated as
  mandatory that now reads should.
- State the four words of force in full: must and must not allow no departure; should and the newly
  defined should not set the default, from which a stated reason allows departure; may leaves a
  choice ([form follows risk](docs/governance/charter.md#form-follows-risk)).
- Quote the single definition of fidelity, clarity, and elegance (信、达、雅) word for word in
  [communication](docs/governance/communicate.md#write-for-fidelity-clarity-and-elegance); the charter, the
  README, and the writing requirement link to it instead of restating it.
- State the stop rule once, in the [charter](docs/governance/charter.md#purpose), with every condition the
  pages named; a consequence counts whether or not it is irreversible. The other pages link to it.
- Name the two data admissions: asset admission for the eight conditions of a durable asset, and use
  admission for a specified use. An admitted asset may serve the uses its last condition lists; any
  other use needs its own use admission. Define critical management chains as the data chains that
  feed key management decisions or reports.
- Correct smaller references and wording: the four non-negotiable boundaries where "hard boundaries"
  stood, the classification basis, permission for every intended use, the agreed lifecycle state
  linked to the delivery states, projections that become a source of truth only by explicit
  authorized designation, weak structural signals as a description rather than a condition, L0 named
  low risk in the charter's table, the end-to-end result of a whole task with its task lead, and
  repeated Agent work stated plainly.
- State the value of data work alike in the README and the charter: judgments, data assets, and
  actions that can be explained, checked, and relied on within clear limits. The README had left
  out actions.
- Run GitLab's Linux jobs in the current `node:26-trixie` image, with Node 26.13.1 and a refreshed
  Debian base.
- Run GitHub's jobs and GitLab's Linux jobs with Mise 2026.11.11, which the Linux jobs install from
  the project's package registry. GitLab's macOS and Windows jobs keep the Mise that is installed
  on their runners.
- Run ETHOS 0.2.0-beta.11 in every lane and hosted job, keep hosted CI artifacts for 14 days,
  generate the GitHub workflow with `jdx/mise-action` v5.2.7, and retry the source checkout of the
  GitLab Windows jobs up to three times.
- Declare a release age of 24 hours in the Mise configuration, so that a tool declared there takes
  a release only once it is a day old. ETHOS stays pinned to its release archives.
- Turn the governance README into a navigation index and move its rules, by reader task, to
  `docs/governance/change-and-release.md` and `docs/governance/checks-and-ci.md`, which link to
  installed ETHOS and the contributor procedure instead of restating them. Links to the former
  README sections now point to those pages.

### Removed

- Remove the Prettier and Taplo configuration files, which repeated the policies that installed
  ETHOS ships and always applies; formatting is decided by the same settings as before.
- Remove the local verification and installation commands from the release declaration, which
  ETHOS 0.2.0-beta.6 retires; the hosted jobs and the proof keep running the repository's checks.
- Remove the History rows and their links to both Forges, and each peer's repository address from
  the release declaration, so that no shared file names a peer. Each clone keeps its peers' web
  addresses in its own Git configuration.
- Withdraw the offline-tool downloads attached to the 7.0.11 and 7.0.12 Releases from both Forges,
  with the packages of the retired toolkit and the CI history before 8.0.0, as the owner decided
  on 2026-11-01. Each affected Release keeps its tag and notes and now states the withdrawal; this
  corrects the 8.0.0 note that earlier editions keep their attached downloads.

## [8.0.0] - 2026-11-01

### Added

- Add shared Git exclusions for editor state and Finder metadata without excluding
  guideline source from checks.
- Add [DR-0005](docs/decisions/dr-0005-change-closure-scope.md): a Change closes on the tasks
  it delivered. An unfinished task that waits on an unavailable environment keeps its line
  without a checkbox, states its reason and returns through a new Change.

### Changed

- Move the declared ETHOS supply from 0.2.0-alpha.15 to 0.2.0-alpha.25 and bind the repository's
  runtime to it, keeping 0.2.0-alpha.24 as the rollback. Along the way the releases lowered the
  per-file ceilings to 500 lines for documents and for code in every registered language, which
  this repository already meets; declared Windows ARM64, so GitLab's Windows ARM64 jobs install
  ETHOS; shortened the installed runtime's directory on Windows; and read text as UTF-8 on every
  host, which those jobs, in code page 936, need. GitLab jobs keep the Mise data and cache under
  their own execution root and write Windows shims as files, because the Windows runner refuses
  the copy of the Mise executable shim.
- Run GitLab's Linux jobs in the current `node:26-trixie` image, which the runners now admit.
- Return GitLab's Windows ARM64 jobs to the hosted acceptance, which `rebind-ethos-alpha-21`
  withdrew under DR-0005: since 0.2.0-alpha.25 they run the complete verifier.
- Run the hosted jobs on both Forges with Mise 2026.10.24; GitLab's jobs install it from the
  project's package registry.
- Align the main specifications with the delivered guidance and checks: two
  work-practice scenarios follow the current communication and evolution topics,
  quality, verification, tool-supply and publication no longer name retired checks
  or commands, and the quality and repository-governance purposes cover only their
  remaining requirements.
- Generate the GitHub and GitLab verification pipelines from installed ETHOS's common CUE
  model with DDWG parameters, and refuse drift in `check`. GitHub source checks move from
  `docs-verify.yml` to `ci.yml` and accept manual dispatch; GitLab source jobs become
  `verify:<os>:protected` and `verify:<os>:review`. Runner identities and deadlines are
  preserved; hosted acceptance remains separate.
- Prepare v8.0.0 for incompatible review duties and reader routes. Replace v7.0.12's
  minimum monthly and quarterly review frequencies with defaults the responsible owner
  may adjust for a recorded reason and next review time. Preserve the review purposes
  and useful results; add weekly judgment calibration as a default. Before upgrading,
  recheck work agreements and [review cadence](docs/governance/evolve.md#cadence-and-responsibilities),
  update links from `docs/governance/ethos.md` to repository governance (`docs/governance/README.md`),
  and update [DR-0001's renamed path](docs/decisions/dr-0001-human-ai-collaboration.md)
  and affected topic anchors. Published v7 editions remain unchanged.
- Organize the seven-topic task map around direction, data, delivery, and collaboration.
  Link failure diagnosis directly from the task map and analysis opening.
  Put examples beside their practice and keep procedures in Contributing, authority in
  governance, and configuration in its reading map. Decisions retain durable rationale;
  OpenSpec tasks retain bounded actions, completion checks, stable IDs, and truthful states.
- Explain Agent delegation, member review, and authorized acceptance with ordered steps
  and two explicit outcomes, without a duplicate diagram; preserve responsibility and
  permission limits.
- Clarify responsibility across data acquisition, production, analysis, modeling,
  data science, development, platforms, infrastructure, product and technical management,
  governance, and delivery. Existing owners decide business meaning, data models,
  implementation, lifecycle, and technical choices. Professional and engineering owners
  verify their work, including failed and uncovered cases; no separate testing team is required.
- Separate data availability, professional usefulness, and permission for the intended use.
  Acquisition, processing, exploration, and use need their applicable authorization;
  Agents remain within delegation. Unknown meaning, quality, or historical availability
  limits conclusions without stopping otherwise authorized exploration. Proven late
  availability requires replacement or exclusion and rerunning affected results before use.
  Shared changes also require compatibility, consumer migration, operational checks,
  acceptance, recovery, and maintainer responsibility. Combined stages retain these judgments.
  Describe feasibility, value, production qualification, permission, and observed adoption
  as separate judgments. Pair each of the eight durable-asset conditions with the
  evidence to inspect, using the existing work record.
  In the shared-identifier example, compare old and proposed joins at the same snapshot
  and cutoff; inspect match changes, duplicate rows, and historical identity mappings.
- Frame decisions against a comparison baseline with the smallest sufficient model,
  consistent classification, interacting causes, and cross-cutting constraints.
  Clarify that verified facts correct judgments without granting permission or
  waiving an authorized commitment; report the conflict and its impact to its owner.
  Separate discussion, readiness, and approval; meeting records identify each decision's
  authorized owner, actual date, and basis, and each action's owner, deadline, and completion
  condition. Deferred decisions need a resolving action and revisit time, including
  timing-based waits. Preserve the justified single-lead
  default, interface responsibilities, complete L1/L2 records, and every agreed completion
  condition. Managers resolve cross-domain conflicts and long-standing decisions promptly.
  Routine work owes its agreed outcome, not exceptional performance on every occasion.
- Let feedback revisit the affected judgment rather than restart valid work. Define the
  task again for changed subjects, outcomes, or boundaries; keep action and acceptance duties.
- Admit preventive practice for an observed problem, substantiated material risk, or
  applicable duty. Retain bounded trials, ownership, net-benefit evidence, review, and exit;
  mandatory safeguards need not wait for an incident or practice admission. Address recurring
  problems and concentrated tacit knowledge through coaching and reusable prevention.
  Downstream feedback revisits value, meaning, and quality without granting another use.
- Define fidelity, clarity, and elegance as separate writing aims. Preserve facts,
  qualifications, responsibility, fluency, and aesthetic and cultural judgment in answers,
  updates, meeting records, and escalations, without fixed deletion quotas or layouts.
- Use native YAML front matter, one body heading, tool-grouped configuration, and EditorConfig.
  Prettier 3.9.10 owns Markdown spacing at width 100 with preserved prose wrapping;
  installed ETHOS supplies Taplo for TOML formatting. Keep tight and loose lists,
  literal examples, and native checks and fixes consistent, with independent non-spacing lint.
- Use installed ETHOS for prose, official OpenSpec validation, local links and fragments, external-link reachability,
  document metadata, decision records, source formatting, configuration
  checks, Changelog structure, and inherited commit grammar. The profile declares no
  proof gates of its own; document output does not prove shared-product acceptance.
- Admit the same governed signed merge graph on both Forges while retaining protected
  branches, required checks, and signatures. GitHub's source matrix includes Linux ARM64
  alongside Linux x64, macOS, and Windows. GitLab Windows jobs share one project-scoped
  resource group, with unchanged verification coverage, deadlines, and trust boundaries.

### Removed

- Remove the Node maintenance toolkit: `tools/`, `tests/`, `package.json` and its lock, the
  OSV Scanner supply and dependency audit, the offline bundle with its builder, acquisition
  and workflows, and the profile's repository gates. The contributor commands
  `node tools/docs/cli.mjs check` and `audit`, `node tools/ci/install-native.mjs`, and
  `node tools/ci/offline-bundle.mjs` are removed without replacement. Installed ETHOS runs
  every remaining check; contributors install it with `mise run bootstrap`, and reading
  the guidelines still needs no installation. Earlier editions keep their tags, notes, and
  attached downloads.
- Stop verifying Changelog comparison links and tag coverage. History rows remain reader
  navigation; installed ETHOS checks the Changelog structure, and its release tag admission
  requires the tag to match `VERSION`.
- Retire the `tool-supply` specification. Reading without installation, source-event tag
  routes, and command and CI-name currency move to guidance discovery, publication, and
  verification.
- Remove the duplicate edition label. The charter links to `VERSION`; version notes and
  signed-release checks retain their existing owners.
- Remove tests that freeze guideline wording, titles, paragraph positions, and reading order.
  Keep substantive duties in their topic and specification owners; source checks cannot
  certify meaning or reader understanding. Reader routes keep the task map and actual
  member and Agent journey review.
- Remove the whole-file character blacklist. New authored prose still requires English;
  quoted originals, historical text, and meaningful literals keep their bytes.
- Remove duplicate work-loop and data-use diagrams, custom diagram CSS, disconnected
  blocks, and wide data-use tables. Ordered steps, local evidence, and existing decision
  and role tables retain stages, relationships, return conditions, and authority limits.

### Fixed

- Install ETHOS on GitHub's hosted verification runners from its published release. The
  generated jobs ran `mise exec --locked -- ethos` without a declared ETHOS supply and failed
  on every platform from 2026-10-14. `.config/mise/config.toml` now carries the release's own
  Mise declaration, and `.config/mise/mise.lock` pins its archives for Linux x64 and ARM64,
  macOS ARM64 and Windows x64 and ARM64.
- Accept valid byte-exact text declared with Git `-text` while retaining UTF-8
  and NUL checks for native text carriers. Preserve declared binary assets and
  leave inspected bytes unchanged.
- Correct contributor guidance: the full native graph includes official OpenSpec
  validation; registry checks do not establish reading order or reader understanding.
- Restore direct routes to historical data evidence, use decisions, modeling responsibilities,
  operational safeguards, and Agent preconditions. Keep shared-tool quality guidance reachable
  from full task descriptions and require decision rationale to pair risks with chosen controls,
  remaining limits, and revisit triggers. Match the escalation recommendation to
  its options and costs without confusing rescheduling with use approval;
  authorized evidence work can continue. Clarify L2 evidence review and policy-defined
  reviewer separation without requiring another team; return unmet work for revision.
  Keep the task lead's judgment of delegated work distinct from professional judgments
  and use decisions owned by others.
- Let a qualified peer publish while the other is unavailable. The returning peer receives
  the same signed objects after its own checks. Keep missing delivery and links
  pending and retire absorbed proposal refs per accepted peer, preserving active reviews
  and required evidence. Publication does not establish observed team use.
- Make emergency containment reachable from charter and delivery guidance. Cover data,
  production, downstream results, permissions, and compliance through discoverer containment,
  responsible-person follow-through, escalation, and correction checks. Management safeguards
  for members who honestly disclose problems remain a separate duty; local rules preserve
  professional judgment.

### Security

- Pin GitLab's Linux jobs to the digest-bound stable Node 26 image, which the runner admits
  only by that digest. Image and ETHOS findings stay with their actual subjects and owners.

## [7.0.12] - 2026-10-04

### Fixed

- Keep online registry caches in a short, isolated temporary directory and
  remove them after success or failure. Preserve audit reports and diagnostics
  without leaving caches to break the next Windows checkout.
- Use native filesystem identity for OpenSpec report roots on Windows, including
  short-path aliases. Keep temporary format and lint checks bound to Git source,
  so installed dependencies and caches cannot masquerade as source files.
- Use native OSV dependency auditing with complete raw findings, bounded
  execution, and always-retained CI evidence. Limit the human-approved exception
  to its exact development input and expiry; unrelated findings still block.
- Supply official raw native binaries through the existing installer and
  offline bundle, checking exact sizes and digests without repackaging.
- Extract verified data and native-tool archives under the current executor's
  ownership, without requiring container permission to adopt a packaging
  machine's user identity. Preserve native failure and timeout diagnostics.
- Restore overwrite risk, mechanism analysis for delays and recurring disputes,
  immediate correction of disproved judgments, and meeting-decision ownership,
  deadlines, and completion criteria.
- Restore unverified citations as hard risks and the limits on using one
  metric to judge a person's overall worth or monthly review to rank people.
- Require correction after a boundary breach and visible document status in
  analysis, proposal, and decision titles.
- Preserve conflict resolution, the task lead's final judgment, necessary
  improvement before completion, and the limits of local metrics. Keep shared
  evidence calibration within the approved task and periodic review cadence.
- Restore the prohibition on uncoordinated shared edits and closing work of
  unknown ownership; make the charter table prohibit crossing limits.
- Clarify human result inspection, action-authority order, high-risk
  acceptance, actual data-change acceptance, provenance, and Agent execution.
  Restore honest-disclosure, score, capability-review, and emergency-accountability
  limits at their owners.
- Require Agents to read complete, current, claim-matched verification results
  before summarizing; selected success excerpts cannot replace that inspection.
- Require analytical conclusions to name their next verification action
  alongside confidence, limits, and the observation that would change the
  judgment.
- Preserve official OpenSpec findings instead of accepting successful summary
  totals alone. Reject warning output and incomplete, wrong-root, duplicate,
  or inconsistent reports at the existing verifier.
- Restore the Agent's stop conditions for an unidentified task owner, another
  person's uncommitted work, and work of unknown ownership. Name the task owner
  and supervisor in task-start calibration without adding a meeting or approval
  step.
- Check every Git-selected Markdown file with the native core and one TOML
  policy; ambient configuration can no longer hide source defects.
- Remove the redundant Markdown lint wrapper and its unused dependencies while
  retaining native rule diagnostics, literal filenames, and comment controls.
- Preserve meaningful blank lines in fenced and indented code through native
  Markdown rules while still rejecting padding between reader blocks.
- Resolve navigation through native GFM table cells; links truncated by a cell
  separator or outside the visible columns cannot satisfy a reader route.
- Keep single-paragraph list items together even when their text wraps; check
  genuinely multi-block lists for consistent separation with the native rule.
  Separate general rule-change, review, and management duties from neighboring
  paragraphs without changing their scope.
- Preserve meaningful blank lines in code and data strings; native TOML
  formatting checks syntax and layout without changing values or comments.

### Removed

- Retire completed Change copies from the current tree after obligation and
  consumer review. Historical references retain exact Git provenance on both
  Forges; original source, tags, and verification evidence remain unchanged.

## [7.0.11] - 2026-10-03

### Fixed

- Update the decision check's native shell lexer to the stable release,
  preserving compound-command boundaries, quoted text, and ordinary rationale
  without executing inspected input.

## [7.0.10] - 2026-10-03

### Fixed

- Resolve reader navigation from actual Markdown links and visible opening
  cues; hidden examples no longer satisfy routes, and legitimate titles and
  references remain usable.
- Make source-link and concurrent-install tests independent of earlier runs and
  native-tool caches. Source confinement, exclusive installation, and retained
  cache permissions remain required.

## [7.0.9] - 2026-10-02

### Fixed

- Reject prose defects before unrelated native source prerequisites, and
  inspect release-tag types in one native Git observation. All checks and
  deadlines remain required.
- Balance native prose tests across the bounded workers and batch independent
  samples without losing inputs, findings, or source-preservation checks.

## [7.0.8] - 2026-10-02

### Fixed

- Run the complete documentation test inventory with at most two concurrent
  test files, avoiding CPU-dependent oversubscription on shared runners.
  Existing deadlines and every quality boundary remain unchanged.
- Test OpenSpec's offline environment at its actual invocation owner without
  repeating unrelated repository prerequisites. Full source verification still
  executes the real pinned tool.

## [7.0.7] - 2026-10-02

### Fixed

- Decision guidance again requires the actual decision, decision owner, date,
  and basis in the existing work record. A deadline does not establish when
  approval occurred.
- Task guidance uses plain language for existing work records and actual
  publication. Responsibilities and acceptance requirements are unchanged.
- Evolution guidance again requires reusable prevention when a problem spans
  work cycles, even without recurrence or impact across people or projects.
- Offline bundle acquisition preserves completed downloads when another
  concurrent call fails.
- Managed binary caches and bundle-download paths reject linked parents
  without changing existing binary permissions or external files. Offline
  source checks suppress OpenSpec's outbound requests for
  that invocation without changing the user's global settings.

## [7.0.6] - 2026-10-02

### Fixed

- Changelog versions no longer send readers implicitly to one Forge. Every
  section offers clearly labeled GitLab and GitHub history with matching refs
  at the declared repositories. Version headings remain local; one unchanged
  source serves both platforms and offline readers.

## [7.0.5] - 2026-10-02

### Changed

- Updated pinned native Vale to stable 3.24.0 and refreshed source-bound offline
  supply. The two existing prose rules carry native test cases; official rule
  coverage rejects a rule that loads but matches none of its examples. Real
  document and configuration tests remain in the same verification graph.

### Fixed

- Formatting checks every Git-selected format supported by native Prettier,
  including code outside the usual directories and tracked files under normally
  ignored paths. Ambient ignore files no longer exempt source; ignored
  untracked files remain untouched.
- Prose and link checks no longer silently omit tracked current Markdown under
  normally ignored directory names. Native Git selection still excludes ignored
  untracked state; official archives retain their historical boundary.
- Governance and profile descriptions distinguish JavaScript syntax checking
  from semantic correctness and identify native test reports that omit runtime
  warnings. Passing those reports does not establish the shared semantic,
  diagnostic, or subject-applicability contract. This documentation correction
  does not claim an ETHOS product repair or cross-adopter acceptance.

## [7.0.4] - 2026-10-01

### Fixed

- Historical analysis explicitly checks sample-selection bias and explains how
  missingness, delay, conflict, and anomalies affect conclusions. Agents should
  continue with stated assumptions when missing context is not blocking;
  uncertain facts or authority still stop the affected action.
- Local links cannot rely on an ignored cache file, Git metadata, or an
  undelivered alias that happens to exist on the validating host. Valid source
  files, directory routes, and internal aliases remain available; native lychee
  still checks target existence and fragments.
- GitLab source and offline verification jobs name their platform consistently.
  Shared steps use hidden native templates. Both source-event routes admit only
  `v*` tags without `/`; GitLab offline rules use the same family. GitHub offline
  acquisition retains its source and version checks. Runner capabilities and
  full verification remain unchanged.
- Governance routes contributors to the boundary they need, with separate
  authority, quality, supply, and runner sections. Existing decision records
  give clearer alternatives and evidence; their accepted choices are unchanged.
  OpenSpec supply requirements name the single Vale and lychee manifest.
- The OpenSpec entry runs the local official Node CLI directly rather than
  claiming npm execution cannot use a cached package. Its capability guide
  distinguishes new and modified paths, and its lifecycle guidance permits
  official Change-bound sync as well as archive. GitLab source prerequisites
  name both required native tools. Main specs are synchronized with the reviewed
  Change deltas without closing outstanding delivery obligations.
- Remote download retention keeps the latest qualified edition, one rollback,
  and required tool packages. Superseded attachments retire with an explicit
  notice while signed tags, original notes, and source history remain.

## [7.0.3] - 2026-10-01

### Fixed

- Separated check policy, native tool supply, and release identity by
  responsibility. Prettier, Markdownlint, and lychee read native TOML directly;
  executable rules stay with their existing implementation.
- Removed duplicated package formatting and inline link policy, rejected
  misplaced or linked configuration, and verified native selection without
  ambient editor settings. Public commands and department duties are unchanged.

## [7.0.2] - 2026-10-01

### Fixed

- Decision validation rejects reused stable IDs and empty sections. Meaningful
  links, lists, quotes, and tables remain valid; ordinary prose beginning with a
  JavaScript property name no longer crashes command classification.
- Replaced hand-written shell token parsing with a locked, non-evaluating lexer.
  Quoted, compound, glob, and selected literal-operand commands are rejected
  while bare paths and ordinary interpreter prose remain valid.
- Native-tool installation awaits bounded asynchronous cleanup before reporting
  success; persistent errors still fail instead of leaving temporary state
  unnoticed.

## [7.0.1] - 2026-10-01

### Fixed

- Restored original duties lost during compression: explicit decision
  constraints and stable concepts; execution costs and milestones; professional
  data judgments, durable production, and working governance review and
  controls.
- Restored delivery priorities and unresolved decisions without borrowed
  authority, declared communication purpose, meeting focus and deadline
  escalation, measured expression, and precise Agent deliverables. Coaching
  preserves member judgment; managers must not make recurring individual rescue
  the operating model.
- Presented data ownership in a compact responsibility table without adding
  roles, forms, meetings, or a competing rule source.

## [7.0.0] - 2026-10-01

### Changed

- **Breaking:** The contributor installer now selects Vale or lychee through one
  native-tool entry. Offline supply uses a new source-bound bundle schema
  containing both tools and their upstream notices; earlier bundles do not
  qualify this edition.
- Consolidated spelling, repeated-word, concise-expression, and terminology
  checks in native Vale. Reviewed substitutions replace the broad stop-word
  blacklist without treating authority, uncertainty, or passive voice as errors.

### Fixed

- Decision records reject additional and nested sections while preserving
  technical terms and evidence links. The native Markdown parser also recognizes
  explicit package license sections without treating examples as license
  notices.
- Actual document control comments cannot disable prose rules, including nested
  and entity-encoded comments; literal examples remain valid.

### Removed

- The textlint, CSpell, and write-good pipelines, their packages, configuration,
  and parser adapters. No alternate or optional retired checker remains.

## [6.1.1] - 2026-10-01

### Fixed

- Decision records now reject quoted or list-nested terminal commands, task
  checkboxes, and code that imitates required section headings. The existing
  Markdown parser preserves meaningful rationale and evidence links.
- Decision records link to code and execution evidence instead of embedding code
  blocks or raw HTML that could hide task progress. Ordinary Markdown, inline
  terms and evidence links remain valid. Department duties are unchanged.

## [6.1.0] - 2026-10-01

### Added

- Native prose and terminology checks for repeated words, filler, and technical
  terms in current Markdown, including headings and quoted reader examples.
  Code, deliberate uncertainty, and department obligations keep their meaning.

### Changed

- Extended source-bound offline tools with the same locked prose rules used by
  local verification and both CI planes.

### Fixed

- Bound native temporary-stage cleanup retries after the Windows tool installer
  reported a removal failure; persistent errors still fail.

## [6.0.1] - 2026-10-01

### Changed

- Updated the native package-manager requirement to stable npm 12.2.0 and
  rebuilt source-bound offline supply. Department rules and tool dependencies
  remain unchanged.

## [6.0.0] - 2026-10-01

### Changed

- **Breaking:** Contributor and CI commands now require the exact npm version in
  the native package manifest, rather than accepting Node's bundled npm. Offline
  installation retains that prerequisite and never updates the host.
- Bound offline supply to the complete package manifest so a changed native tool
  policy cannot reuse a formerly qualified bundle.

### Fixed

- Install the declared npm before hosted runtime caching, and resolve the
  actually selected npm on Windows rather than Node's older bundled copy.

### Removed

- The implicit GitHub CLI and credential requirement for public bundle
  downloads. The existing Node runtime retrieves the exact pinned asset.

## [5.2.4] - 2026-09-30

### Changed

- Refreshed the compatible documentation-tool dependency closure and rebuilt its
  source-bound offline bundle. Direct tool versions, working rules, and reader
  routes remain unchanged.

## [5.2.3] - 2026-09-30

### Fixed

- Restored omitted qualifiers for professional judgment, recorded scope
  decisions, incomplete Agent work, and management responsibility after a
  complete comparison with the former unified guideline.
- Clarified that meeting acceptance criteria does not grant an executor
  authority to accept the work, and that a blocked dependency leaves independent
  authorized work available.

## [5.2.2] - 2026-09-30

### Changed

- Refreshed compatible transitive packages in the locked documentation toolchain
  and rebuilt its source-bound offline supply. Direct tool versions and the
  team's working rules remain unchanged.

## [5.2.1] - 2026-09-30

### Fixed

- Split GitLab Linux review from protected source and offline jobs, with
  separate Runner capabilities and regression checks for cross-boundary routes.

## [5.2.0] - 2026-09-30

### Added

- Declared GitLab macOS and Windows source and offline-release jobs alongside
  Linux, with separate native review and protected runner routes.

### Changed

- Refreshed the locked CSpell release to 10.3.6 for the next offline bundle.

### Fixed

- Rejected GitHub source workflows that omit an accepted or proposal trigger
  while retaining an otherwise valid three-system job.
- Rejected hidden job and step skips, tolerated failures, and matrix exclusions
  in hosted checks, plus hidden GitLab global setup or includes.
- Isolated the empty-cache offline test from inherited Windows npm configuration
  so a warm CI cache cannot mask a missing offline package.

## [5.1.0] - 2026-09-29

### Added

- Added explicit post-tag live link qualification with pinned lychee while
  keeping source verification offline and broken comparison links fatal.

### Changed

- Removed the redundant npm-major pin from the Node toolchain and offline
  bundle. Release qualification now exercises the available npm against the
  locked package cache rather than treating a version number as portability.

### Fixed

- Documented the source-bound offline bundle build, signed dual-Forge release
  order, and separate retrieved-asset and host checks. The same frozen bundle
  bytes go to both Forges; independent rebuilds are not claimed byte-identical.
- Restored the follow-up rule: keep the subject, definitions, and evaluation
  criteria stable, or disclose and justify a changed frame.
- Kept registry metadata available to ETHOS while making the title the first
  visible content on GitLab and GitHub guidance pages.

## [5.0.6] - 2026-09-29

### Fixed

- Bound the direct OpenSpec command to the installed locked package instead of a
  POSIX-only shim path or a global executable.
- Switched new GitLab jobs to the canonical Linux ARM64 container capability;
  immutable historical tags retain their original Runner selector.
- Removed the second Node test run from ETHOS's document gate while keeping the
  standalone verifier's full test coverage.

## [5.0.5] - 2026-09-29

### Fixed

- Applied the existing format and lint checks to retained OpenSpec Markdown, and
  the one-blank-line rule to every repository text candidate, including archives
  and files without filename extensions.

## [5.0.4] - 2026-09-28

### Fixed

- Kept explicitly selected files in the spelling check even when a CSpell ignore
  rule matches them; refreshed the locked CSpell tool and offline supply.

## [5.0.3] - 2026-09-28

### Added

- Gave members and Agents one illustrative market-history decision path from
  point-in-time research through production and permitted use, with a concise
  communication and delegation example.

### Fixed

- Clarified task lead, decision owner, reviewer, and acceptor roles without
  imposing a form on light work; separated data admission from observed adoption
  and exposed fact-versus-action authority conflicts.
- Restored distinct data projections and production permission checks, Agent
  delegation constraints and verification time, correction signals, actionable
  status updates, and the boundary for making Agent output a durable fact.

## [5.0.2] - 2026-09-27

### Fixed

- Removed host-specific extended attributes from the offline bundle and made
  archive warnings fail verification instead of silently passing on Linux.

## [5.0.1] - 2026-09-27

### Fixed

- Aligned the changelog gate with Keep a Changelog's valid `[YANKED]` marker,
  category ordering, and first-release tag link while retaining release identity
  and comparison-ancestry checks.

## [5.0.0] - 2026-09-27

### Changed

- **Breaking:** Documentation verification and its offline bundle now require
  Node 26 and npm 11 instead of Node 22 and npm 10. Updated the locked OpenSpec
  and Prettier tools to their current stable releases.

### Fixed

- Restored the three outcomes of a task; clarified who may decide versus what
  counts as evidence, how to divide a problem completely, and when exploratory
  data or code is ready for shared use.
- Reinstated monthly review of real work and weak signals and quarterly review
  of whether rules and tools earn their cost, without a mandatory weekly meeting
  or a new reporting form.
- Pinned GitLab CI to a digest-addressed Node 26 image admitted by the Linux
  ARM64 Runner's local-only image policy, removing a floating-tag pull from its
  declared job path.
- Reorganized canonical OpenSpec requirement prose to satisfy native strict
  validation without changing department work obligations.

## [4.2.1] - 2026-09-26

### Fixed

- Closed a release-validation gap with a post-publication GitLab job that
  obtains the source-pinned bundle from the same project's package registry. It
  refuses redirects, altered bytes, and mismatched tags before installation;
  hosted success remains a separate release acceptance requirement.

## [4.2.0] - 2026-09-26

### Added

- Added a source-pinned offline verification bundle and a local installer that
  uses a complete locked npm cache and pinned lychee assets without contacting
  either Forge during installation. Bundled third-party tools retain their own
  licenses; the repository's MIT grant remains for its source and documentation.

## [4.1.1] - 2026-09-26

### Fixed

- Made GitLab CI obtain its SHA-256-pinned lychee archive from the same
  project's package registry instead of depending on GitHub Releases.

## [4.1.0] - 2026-09-26

### Added

- Adopted the MIT license for repository source and associated documentation.

### Fixed

- Restored explicit evidence contrasts, diagnostic and solution criteria, Agent
  stop and scope checks, and accountable management boundaries in the existing
  English topic pages. The rejected fixed meeting cadence remains out.

## [4.0.1] - 2026-09-26

### Fixed

- Reject history comparisons outside a release's ancestry and repair the
  `v4.0.0` comparison after the signed history rewrite.

## [4.0.0] - 2026-09-26

### Added

- A task-oriented reading map with a short human entry and a bounded Agent
  entry.
- An independent GitHub repository and CI/CD plane alongside the organization’s
  GitLab publication plane.
- Locked spelling and dependency-audit checks in the shared documentation
  quality path.

### Changed

- **Breaking:** Replaced the former root monolith with a charter and semantic
  topic pages; current tracked guidance and OpenSpec text use English.
- Material repository changes use one official OpenSpec Change, while ETHOS owns
  Work Lanes, admission, proof, acceptance, and governed publication.
- Restored risk-scaled work obligations and review meanings in the short reader
  route without restoring the old fixed management cadence.
- New commits require scoped Conventional Commit subjects; historical identity
  correction is admitted only through ETHOS rather than a `.mailmap`.

### Removed

- Retired copied method packs, the unconsumed root evidence directory, fixed
  diagram/card quotas, and obsolete current-document scaffolds.
- Removed non-official `scope.toml` companions, redundant placeholders, and a
  superseded decision record from the present tree. Git retains their original
  objects without retroactive lifecycle certification.
- Removed browser-backed rendering and its CI supply chain after the sole
  diagram proved redundant with the surrounding guidance.

### Fixed

- Bound both hosted documentation checks to real Git checkouts and a common
  verification sequence while keeping local, GitLab, and GitHub results
  separate.
- Normalized tracked text checkout to LF across supported hosts.
