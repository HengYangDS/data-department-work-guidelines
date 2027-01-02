---
subject: data-department-work-guidelines:land-and-publish
role: how-to
state: canonical
relations: {}
---

# Land and publish

A maintainer runs these steps once a Change's tasks are ticked and its Work Lane can be proved,
to prove the exact commit, land it on the accepted branch, publish it to each Forge, observe each
delivered run, and archive the Change. They end when the archive commit is landed on the accepted
branch and each Forge's run at it has passed.

## Prove and land

Prove the exact commit with
`ethos prove --execute --full --change CHANGE_ID --expect-head OID --json` and follow its
candidate and accepted-root results. Then land it on the candidate branch with
`ethos land --expect-head OID --root WORKTREE --json`, and move the accepted branch to that
candidate with
`ethos land --closeout --expect-head ACCEPTED_HEAD --candidate-head OID --root MAIN --json`;
each previews, and the `next` command it returns applies. Write each section's evidence to the
main checkout's `build/evidence/CHANGE/` from the start: `build/` is untracked local state,
and a lane's copy is not carried into the record when the lane retires. Evidence there stays
while its Change is the current evidence owner; the Change's tracked record keeps what a later
maintainer needs beyond that. Publish the head with
`ethos publish --peer PEER --ref refs/heads/ACCEPTED --probe-remote --expect-head OID --json`,
one Forge at a time, and run the receipt command it returns. A published branch advances only
by fast-forward; a wrong commit is corrected by a later Change, not by rewinding it.

## Publish to GitHub through the proposal ref

GitHub's accepted branch requires the workflow's own check on the exact commit, and a commit
the branch has not carried has no such check: publishing it there is refused with
`GH006: Protected branch update failed … Required status check "verify (macos-latest)" is expected`,
and the run that push would have started never begins. Publish the same head to the proposal
ref first,
`ethos publish --peer github --ref refs/heads/proposal/LANE --probe-remote --expect-head OID --json`,
read that run of the head until it ends, and then publish the accepted ref; both pushes are
`ethos publish`'s, and do not push by hand around a refusal.

## Check the commit's identity

GitHub's accepted branch requires trusted signatures as well, so a push carrying a commit the
Forge cannot verify is refused with the same `GH006` status and a different cause, which its
`verification.reason` names: `no_user` says the commit's author email matches no account there,
and an empty address matches none. The proposal-ref route does not clear that cause: a run
tests a commit and cannot give it an identity, and no run of any ref repairs a commit. Correct
the commit's identity first:
`ethos lane repair-signature --corrections PATH --expect-head OID --json` previews the
rewrite, and the `next` command it returns applies it with `--apply --authorize`. The
corrections file is JSON keyed by commit id, each value holding the `author` and `committer`
objects with their `expected` and `replacement` name and email; preview the repair and read
the request it prints before applying it.
The trust requirement itself is the
[publication requirement](../../openspec/specs/publication/spec.md#requirement-published-history-changes-only-by-a-recorded-exception).

## Observe each Forge's run

The check's name is the workflow's own, so read it from
`.github/workflows/ci.yml` when the job or its matrix changes. Before calling a Forge
delivered, observe its ref at the head and follow that ref's own run at the head until it
ends. `gh run list --branch BRANCH --commit OID` or `glab ci list --ref BRANCH --sha OID`
finds it, with the branch's short name and the full commit OID; an abbreviated OID finds
nothing, and a run not listed yet is looked for again. A GitHub run cancelled because no
hosted runner took it tested nothing, and the observation reports that peer as `unacquired`
(gap `hosted_run_unacquired`), an open state rather than a failure: rerun it once with
`gh run rerun RUN_ID`. Then read the runs of the head with
`ethos publish --observe-hosted --expect-head OID --json` from a checkout at that commit; that
Forge's own state must be `passed`, and if it reads `running`, read it again once the run it
reports as running ends. The observation reads every CI peer by commit, not by ref, so an
earlier ref's run of the same head, such as the proposal branch's, can make that Forge read
`passed` before the published ref's run is listed. A peer not yet published shows `no_run`
(gap `hosted_run_missing`), which blocks the observation until its run is listed; one that
could not be read, such as when its Forge gave no usable answer, shows `unknown`, an open state
read again, since a second call usually answers.

## Retire the proposal ref

Once the accepted ref is delivered, retire the proposal ref the
same head was published to:
`ethos publish --retire --ref refs/heads/proposal/LANE --probe-remote --expect-head OID --json`
derives the request from the live peers and writes a receipt that names each peer's expected
value; read those values, then apply it with
`ethos publish --retire --receipt PATH --receipt-sha256 DIGEST --apply --authorize --expect-head OID --json`
and read `git ls-remote --heads PEER` back. ETHOS retires a proposal ref only while the
accepted branch contains its content, and a peer that never had the ref shows an
absent-to-absent entry rather than a failure. A preview that could not read a peer's answer
is run again: a second call usually answers. When a peer stays unreadable, add `--peer PEER`,
naming a peer that can be read, to the preview to retire that peer alone; the receipt fixes
that choice, so the apply command it returns takes no `--peer`. The peers are independent, so
one peer's failure holds only its own retirement, and the remaining peers' refs stay owed until
they answer.

## Archive the Change

Archive the Change with
`ethos lane archive-change --change CHANGE_ID --expect-head OID --json`, applied as its result
says, once every obligation it declares has evidence: a source-only Change may archive before
it lands, and one that still owes delivery, such as to a Forge that is down, stays active
until it has it. The [task rules](../../openspec/config.yaml) say how a task leaves, and
[DR-0005](../decisions/dr-0005-change-closure-scope.md) why. The archive is a new commit:
check its signature, prove it, and land it the same way. Installed ETHOS sets the refs that
each peer of the [release declaration](../../.ethos/release.toml) receives, and the
[history requirement](../../openspec/specs/publication/spec.md) states how their history is
kept.
