## Context

See [proposal.md](proposal.md). The move follows ETHOS's successor-first adopter cutover, as the
0.2.0-beta.12 bind did: bind the release in the lane, prove, publish for review, land, and publish
the accepted head. The release's one breaking change, the end of Windows, meets nothing here. What
this repository meets is the common CI model's new `jdx/mise-action` pin, which only this
repository's own projection check can show: the release's known defect
`shipped-model-change-not-rendered-for-adopters` says ETHOS's own checks do not render a governed
repository's declaration under a changed model. The release's other known defects were read at its
tag (`defects/` in `v0.2.0-beta.13`). Two bear on the cutover: a rollback across a changed hook
launcher is refused, and that defect's own record says the launcher has not changed since
0.2.0-alpha.19; and a publication whose one read-back fails ends `outcome_unknown`, which a repeated
probe and apply after a pause of seconds resolves.

## Goals / Non-Goals

**Goals:**

- Run every gate and lifecycle command of the guidelines, locally and in the hosted jobs, on
  0.2.0-beta.13.
- Keep the 0.2.0-beta.12 runtime as the rollback until the landing is accepted.

**Non-Goals:**

- Changing any guideline, specification, Skill, gate or declared command.
- Moving the hosted jobs' own Mise version or any supply that the common model does not move.
- Recording releases under `[release.upgrade_from]`: that table belongs to a release's own
  journey, and the repository binds a release here, it does not publish one.

## Decisions

- Copy the release's own declaration into the `[tools."http:ethos"]` table, the form the repository
  holds, and lock it with native `mise lock`. The release declares exactly the three platforms of
  `lockfile_platforms` (linux-arm64, linux-x64, macos-arm64), and each checksum equals the
  release's `SHA256SUMS` and its published asset digest. The lock keeps `lockfile_version = 3`.
- Bind the release although it was published less than a day ago (2026-12-04 16:27 UTC). The
  configuration's `minimum_release_age` governs what Mise resolves for a declared tool; the ETHOS
  declaration names one version by its URL and checksum and resolves nothing. The two earlier binds
  took their release within an hour of its publication: 0.2.0-beta.11 in commit `0f598817`, which
  declared the release age, and 0.2.0-beta.12 in `f20d0749`.
- Bind the runtime with the locked console's `hook install`, which keeps the selection it replaces
  as the rollback. Reason: one installed runtime decides every lane of the family, and a rollback is
  an activation of the held runtime, not a second declaration.
- Apply the projection only for the drift that `ethos lane project --check` reports under the new
  runtime, through its preview and `--patch … --apply --authorize --expect-head`. The release's
  entry predicts one line, the `jdx/mise-action` pin of the GitHub workflow; the check is the
  reading, not the entry.
- Launch every local proof as the generated hosted job does: `mise exec --locked --` around the lane
  runtime's `ethos prove`, in the work tree, so a declared command gate finds the tools that the
  repository declares. The full proof runs under one host ticket, as the host's admission rules ask
  of a full proof.
- Run `external-links` once on the lane's head before the proof, as Contributing asks of a Change
  that moves the locked ETHOS release. It stays outside both proof sets, so it decides only by its
  own result.
- Record the move under Changed in the Changelog's `Unreleased` section.

## Risks / Trade-offs

- [A gate that passed under 0.2.0-beta.12 fails under 0.2.0-beta.13] → The release's copies run
  reports no new required gap or refusal on the trees it read, which it does not name. If the lane
  meets a failure, it is repaired at its owner, or the family restores the 0.2.0-beta.12
  declaration in a new Change and binds the retained runtime.
- [A local verdict depends on the launch environment] → Launch as the decision above says; the
  hosted jobs of the proposal decide, and they are read before landing.
- [The projection patch changes more than the predicted line] → Apply only what the check reports,
  and read the patch before applying it; a key moved in every generated job, as the known defect
  describes, is a finding for ETHOS, not a patch to take unread.

## Migration Plan

Copy the declaration and lock it, install the locked supply, bind the runtime, check the pipelines,
run `external-links` and the gates, and prove the archived head; then propose, read both Forges'
review runs, land, and publish `dev`. To roll back, restore the 0.2.0-beta.12 declaration in a new
Change, then bind the retained runtime from a Work Lane with the current console's
`hook install --runtime <0.2.0-beta.12 runtime> --reason <text>`.
