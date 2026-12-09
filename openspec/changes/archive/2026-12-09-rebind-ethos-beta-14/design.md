## Context

See [proposal.md](proposal.md). The move follows the successor-first adopter cutover that the
0.2.0-beta.12 and 0.2.0-beta.13 binds took: bind the release in the lane, prove, publish for review,
land, and publish the accepted head. Of the release's two breaking changes, the end of Python 3.12
and 3.13 meets only the runtime that the archive brings, and the derived release tag meets a command
the release steps do not use. What only this repository's own reading can show is what the new
paradigm obligations report on its files and whether its pipelines drift from the common model.

## Goals / Non-Goals

**Goals:**

- Run every gate and lifecycle command of the guidelines, locally and in the hosted jobs, on
  0.2.0-beta.14.
- Keep the 0.2.0-beta.13 runtime as the rollback until the landing is accepted.
- Record what the `changelog-preamble` and `agents-entry` obligations report on this repository,
  for the Change that answers them.

**Non-Goals:**

- Changing any guideline, specification, Skill, gate or declared command.
- Answering the new obligations here: each changes a file that readers or Agents read first, the
  Changelog's preamble and `AGENTS.md`, and is its own reviewed Change.
- Declaring the licence: the release that reads `license` under `[release]` is not this one.
- Moving the hosted jobs' own Mise version or any supply that the common model does not move.
- Recording releases under `[release.upgrade_from]`: that table belongs to a release's own
  journey, and the repository binds a release here, it does not publish one.

## Decisions

- Copy the release's own declaration into the `[tools."http:ethos"]` table, the form the repository
  holds, and lock it with native `mise lock`. Each row comes from `ethos-0.2.0-beta.14.mise.toml`,
  whose bytes are checked against that asset's published digest, and each archive checksum against
  `SHA256SUMS` and that archive's published digest. Alternative considered: the rows another
  governed repository already binds; used only as a cross-check, since a copy of a copy carries its
  errors.
- Bind the release 48 hours after its publication (2026-12-07 14:06 CST to 2026-12-09 14:07 CST).
  The 24-hour cooldown that the 12-08 Change recorded governed the Mise the hosted jobs install,
  which that change moved on 2026-12-08; it does not govern this declaration. The configuration's
  `minimum_release_age` governs only what Mise resolves; the declaration names one version by URL
  and checksum and resolves nothing.
- Install with byte-code writing off and check the installed runtime's files against its manifest
  before binding. `hook install` refuses with `hook_runtime_payload_mismatch` when the installed
  runtime holds a file its manifest does not list, which an interpreter run that writes byte code
  can leave; the sibling governed repository `ddwg-essentials-film` records it as a known open
  defect at that tag, `installed-image-bytecode-refuses-hook-install`, in its archived 0.2.0-beta.12
  Change, which keeps that interpreter under `-B`, and its 0.2.0-beta.14 bind applies that
  workaround. Only files outside the manifest's inventory, `.pyc` files and `__pycache__`
  directories, may be removed, and the inventory is compared again before binding.
- Bind the runtime with the locked console's `hook install`, which keeps the selection it replaces
  as the rollback. Reason: one installed runtime decides every lane of the family, and a rollback is
  an activation of the held runtime, not a second declaration.
- Apply the projection only for the drift that `ethos lane project --check` reports under the new
  runtime, through its preview and apply. The proposal's comparison predicts none; the check is the
  reading.
- Launch every local proof as the generated hosted job does: `mise exec --locked --` around the lane
  runtime's `ethos prove`, in the work tree. The repository's check and the full proof each run
  under one host ticket.
- Run `external-links` once on the lane's head before the proof, as Contributing asks of a Change
  that moves the locked ETHOS release.
- Change the existing `Unreleased` entry that names the ETHOS release rather than add a second one:
  the edition in preparation runs one release, and the entry says which.

## Risks / Trade-offs

- [A gate that passed under 0.2.0-beta.13 fails under 0.2.0-beta.14] → The release reports no new
  gap on the governed trees it read, which this repository's own proof decides for itself. A
  failure is repaired at its owner, or the family restores the 0.2.0-beta.13 declaration in a new
  Change and binds the retained runtime.
- [A reporting obligation is armed in a later release] → Its gaps are read in this lane and handed
  to the Change that answers them before the release that arms them is bound.
- [The projection patch changes more than predicted] → Apply only what the check reports, read
  before it is applied.

## Migration Plan

Copy the declaration and lock it, install the locked supply, check the runtime's inventory, bind
the runtime, check the pipelines, run `external-links` and the repository's check, and prove the
head; then propose, read both Forges' review runs, land, and publish `dev`. To roll back, restore
the 0.2.0-beta.13 declaration in a new Change, then bind the retained runtime from a Work Lane with
the current console's `hook install --runtime <0.2.0-beta.13 runtime> --reason <text>`.
