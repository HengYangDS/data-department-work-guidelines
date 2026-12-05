## Why

On 2026-12-05, publishing the archive commit `b1877022` of the Change
`rebind-ethos-beta-13` to `refs/heads/dev` was refused by GitHub twice while GitLab accepted the
same commit:

    remote: error: GH006: Protected branch update failed for refs/heads/dev.
    remote: - Required status check "verify (macos-latest)" is expected.

A required status check is held per commit. A commit that an accepted branch has never held has no
such check, so the push is refused and the run the push would have started never begins. The engine
reported `publication_push_failed:github:github`, and the `next_action` it returned repeats the same
probe and meets the same refusal. A `git push --dry-run` to the same remote succeeds, because a dry
run does not evaluate the protection rule, so the failure reads as a broken push path until the
peer's own answer is found in the attestation's `attempts[].stderr`.

The maintainer recovered by publishing the same head to
`refs/heads/proposal/20261205-work-20261205-rebind-ethos-beta-13`, which ran the workflow on that
commit; once `verify (macos-latest)` had passed there, the identical `refs/heads/dev` publication
succeeded. Both pushes are ETHOS's own operations, and no refusal was pushed around.
[Prove and land](../../../../CONTRIBUTING.md) already says a Forge must read `passed` and that an earlier ref's
run of the same head can make the observation read early, but it does not say that the check is per
commit, that the first publish of a new commit is refused, or how the check comes to exist.

## What Changes

- Add to "Prove and land" in `CONTRIBUTING.md` the rule that GitHub's accepted branch requires its
  check on the exact commit, that a commit the branch has not carried has no such check and is
  refused, and that the same head is published to the proposal ref first, with that run read until
  it ends, before the accepted ref is published. Both pushes go through `ethos publish`, so the
  refusal is answered rather than bypassed.
- Quote the refusal and name both refs, so a maintainer recognises the failure from the gap and the
  Forge's answer instead of re-probing.
- Record the change under Changed in the Changelog.

## Capabilities

### New Capabilities

None. The Change adds no capability: `CONTRIBUTING.md` states how an existing requirement of the
publication spec is met, and no new behaviour is promised to readers or projects.

### Modified Capabilities

None. The search covered `openspec/specs/publication/spec.md` and
`openspec/specs/verification/spec.md` for every requirement on publication, protected refs and
required checks, and `openspec/specs/guidance-discovery/spec.md` for what the guide may state.
"Published history changes only by the recorded decision" requires the accepted and release
branches to carry protected source checks and forbids bypassing them; "Review and protected CI are
isolated" keeps review and protected jobs apart. The new text contradicts neither and narrows
neither: it tells a maintainer how the existing requirement is met. `.openspec.yaml` therefore sets
`skip_specs`, and the Changelog says so.

## Work duties

No member's or Agent's duty changes. The added step is a maintainer procedure for publishing,
owned by `CONTRIBUTING.md`'s "Prove and land". The charter's topics state what members owe each
other in their work, not how a revision reaches a Forge; against the text before the change and
the other rules on the same act — the publication spec's requirement of protected source checks,
the verification spec's isolation of protected jobs, and the peers `.ethos/release.toml` declares
— the act gains a step, and nobody's duty changes.

## Impact

- `CONTRIBUTING.md`, "Prove and land": one paragraph added.
- `CHANGELOG.md`: one entry under Unreleased, Changed.
- No command, schema, gate or workflow changes. Out of scope: changing GitHub's branch protection
  settings, which the department head keeps as they are, and any change to ETHOS itself.
