## MODIFIED Requirements

### Requirement: Remote download retention is bounded and truthful

Editions from 8.0.0 SHALL attach no download, and downloads withdrawn from
earlier editions SHALL stay withdrawn. Each Forge SHALL keep the native tool
packages that retained source or current CI consume, plus the preceding version
for a CI rollback. Other packages, downloads and CI records without a current
consumer SHALL be retired through native provider operations. Retirement
SHALL NOT rewrite or delete signed tags, source, original release notes or
historical acceptance evidence.

#### Scenario: A superseded release asset is retired

- **WHEN** an attached download is retired
- **THEN** the maintainer removes that exact asset and its download link
- **AND** the Release preserves its original notes and gains an explicit dated
  withdrawal notice without claiming continued offline distribution
- **AND** the next edition's Changelog records the withdrawal.

#### Scenario: An asset is still consumed or its ownership is unknown

- **WHEN** current CI, retained source, an active job, or an unresolved owner
  could require a package
- **THEN** the package is preserved until its consumer or ownership is resolved
- **AND** age or size alone does not justify deletion.

#### Scenario: A deletion set is chosen by recency

- **WHEN** CI records are selected as everything except the newest, or by age
  alone
- **THEN** the selection is refused, because records created after the inventory
  or owned by another lane fall into it
- **AND** the deletion set is frozen instead as exact identifiers whose commits
  are proper ancestors of the release commit, after each Forge's open proposal
  refs are checked
- **AND** every record that belongs to another active lane stays.

#### Scenario: Cleanup is reported complete

- **WHEN** native provider deletion has finished
- **THEN** fresh inventories prove the selected assets absent and retained file
  identities and digests unchanged on each Forge
- **AND** storage reclamation is reported only when provider statistics confirm
  it; deletion acceptance alone does not prove released physical space.

### Requirement: Release operations are reproducible from the contributor route

The contributor guide SHALL name the inputs, commands, order, and separate
checks needed to sign a SemVer edition, publish it on GitLab and GitHub, and
qualify each peer's source jobs. It SHALL distinguish local source proof, each
remote ref and Release, and hosted CI. It SHALL embed no operator credential,
private host path, cache location, or competing lifecycle command. Recreated
tags are qualified as "Published history changes only by the recorded decision"
says.

#### Scenario: A maintainer prepares and publishes a release

- **WHEN** an authorized maintainer starts from the accepted source
- **THEN** the contributor route identifies the exact checks without relying on
  an earlier chat or this host's directories
- **AND THEN** the signed tag, the selected Forge's Release, and its source jobs
  at the release-cut commit are observed before that peer's completion
- **AND THEN** unobserved other-peer delivery remains an open obligation.

#### Scenario: One publication or host qualification is missing

- **WHEN** a Forge Release or a declared host's source job has not been
  observed at the selected source
- **THEN** the release guidance keeps that peer's claim open while reporting the
  checks that actually passed
- **AND THEN** an earlier tag job, local source check, or peer Forge result does
  not substitute for the missing observation
- **AND THEN** an unavailable unselected Forge does not prevent independently
  qualified publication on the selected Forge.

### Requirement: Per-Forge runner isolation protects source verification

Both Forges SHALL run the full verifier only on ARM macOS, selected by the label `macos-latest`:
GitHub on its hosted runner, GitLab on project-locked Runners of its ARM macOS guest, whose tags
add `review` or `protected`. GitLab review and protected jobs SHALL have distinct Runner
identities, accounts, execution roots, caches, and credential reachability. Runners SHALL be tagged-only:
review `not_protected`, protected `ref_protected`. GitLab SHALL protect `dev`, `main`, and `v*`.

#### Scenario: Repository workflow bindings are statically valid

- **WHEN** the repository validates its GitHub and GitLab documentation jobs
- **THEN** GitHub selects its declared hosted runner `macos-latest`, checks out
  first, and installs the locked ETHOS release
- **AND THEN** GitHub admits `dev`, `main`, `proposal/**`, and `v*` push events
  and pull requests targeting `dev` or `main`
- **AND THEN** GitLab selects review or protected project capabilities according
  to the source trust boundary, and every job invokes the same full verifier.

#### Scenario: A declared hosted check is skipped

- **WHEN** a GitHub source job drops its declared host (for example by a matrix
  `exclude`), skips a job or step, or tolerates a required failure
- **THEN** the installed common model or its projection check rejects such a
  source workflow before claiming that its declared host ran.

#### Scenario: Global setup alters a GitLab job

- **WHEN** GitLab adds global setup, an extra default, or a remote CI include
- **THEN** the installed projection check rejects it when generated-pipeline
  drift introduces it.

#### Scenario: Native source routes are trust-separated

- **WHEN** GitLab evaluates a proposal push or merge request
- **THEN** only the macOS review job is eligible
- **AND WHEN** GitLab evaluates `dev`, `main`, or a version tag
- **THEN** only the macOS protected source job is eligible.

#### Scenario: Linux selectors cannot cross the trust boundary

- **WHEN** the repository validates its GitLab source jobs
- **THEN** it declares no Linux source job
- **AND THEN** proposal and merge-request jobs select the review capability, and
  protected branch and tag jobs select a distinct protected capability
- **AND THEN** a Linux job, a missing job, or a job whose tags both a review and a
  protected Runner carry, such as `macos-latest` alone, fails the installed
  projection check before hosted execution is claimed.

#### Scenario: An open proposal has one review pipeline

- **WHEN** a `proposal/*` branch has an open merge request
- **THEN** its branch-push pipeline is suppressed and its merge-request
  pipeline remains eligible for the review runners
- **AND WHEN** the proposal has no open merge request
- **THEN** its branch push may run the review jobs without admitting an
  arbitrary work branch or a protected Runner.

#### Scenario: Runner labels hide a shared native account

- **WHEN** review and protected selectors resolve to the same Runner identity,
  account, workspace, cache, or credential reachability
- **THEN** fleet admission refuses the setup even if CI lint and local checks
  pass
- **AND THEN** GitLab platform proof remains incomplete.

#### Scenario: Untrusted YAML requests a protected native Runner

- **WHEN** a safe job on an unprotected proposal ref asks for a protected
  Runner's tag, regardless of the repository's normal job rules
- **THEN** GitLab's `ref_protected` Runner refuses to schedule that job
- **AND WHEN** a job at a protected `dev`, `main`, or `v*` ref asks for the same
  Runner after its project binding and account isolation are verified
- **THEN** the job can be scheduled and execute the declared verifier.

#### Scenario: Registration tunneling leaves other credential paths exposed

- **WHEN** a GitLab Runner registers or polls through an encrypted tunnel
  while its source clone still uses HTTP
- **THEN** fleet admission separately observes the effective endpoint of each
  credential-bearing path in an actual job
- **AND THEN** transport is not called complete without encryption for those
  paths or an authorized, scoped host-only-network risk decision.

#### Scenario: Fork-origin code cannot run on the GitHub local host

- **WHEN** a pull request head repository differs from the GitHub repository
- **THEN** the GitHub job remains on managed hosted runners with read-only
  contents permission
- **AND THEN** the workflow does not select or expose a local GitHub host.

#### Scenario: A GitLab operating-system runner is missing

- **WHEN** a required GitLab job cannot run on its declared project-specific
  operating-system capability
- **THEN** GitLab platform proof remains incomplete
- **AND THEN** local lint, a job on the other GitLab capability, or GitHub
  success does not substitute for the missing job.

#### Scenario: Local configuration is not hosted evidence

- **WHEN** workflow lint or local proof passes
- **THEN** the repository does not assert that GitHub Actions or GitLab CI
  executed
- **AND THEN** each Forge requires a fresh run at the published revision for
  its own success claim
- **AND THEN** provider credentials and job observations remain independent.

#### Scenario: Emulation is not native architecture proof

- **WHEN** a declared host runs x86_64 tools under emulation
- **THEN** a passing job MAY establish functional execution on that host
- **AND THEN** it SHALL NOT be represented as native x86_64 behavior.

#### Scenario: Release-cut source differs from an earlier accepted source

- **WHEN** a release-cut commit is selected as the version tag's source
- **THEN** the selected Forge's declared source jobs run and pass at that exact
  commit before its signed version tag is first created
- **AND THEN** an earlier green job or another peer's result cannot qualify it
- **AND THEN** an unavailable unselected Forge does not block the selected release.
- **AND THEN** a tag recreated in the rewrite that "Published history changes
  only by the recorded decision" allows is qualified as that requirement says.

#### Scenario: A second Forge receives an already published edition

- **WHEN** the same edition is later published to another Forge
- **THEN** that Forge's own source jobs pass at the same release-cut commit
- **AND THEN** native admission publishes the existing signed tag object and
  unchanged notes without recreating the edition.
