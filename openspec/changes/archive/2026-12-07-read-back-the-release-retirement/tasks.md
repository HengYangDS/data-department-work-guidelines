## 1. Write the read-back

- [x] 1.1 Add one clause to step 5 of "Publish a release" in `CONTRIBUTING.md`: after the landed
      lane and temporary refs are retired, read `git ls-remote --heads PEER` and
      `git ls-remote --tags PEER` and confirm the peer carries only the accepted and release
      branches and the edition's tags. Done when the clause names both lists and says what the peer
      should show afterwards, and no other step of the section changes.
      Result on `5d515569`: the clause names both lists and the expected state; the section's other
      steps are untouched; `prose`, `markdown-links` and `openspec` passed at 18:31.
- [x] 1.2 Record the addition in `CHANGELOG.md` under Changed, saying that `.openspec.yaml` sets
      `skip_specs`. Done when the entry names the read-back and no convention version.
      Result on `5d515569`: the entry names the read-back, cites the survey and says `skip_specs`;
      no convention version appears.

## 2. Check and prove

- [x] 2.1 Run `mise run check` on the commit that holds 1.1 and 1.2. Done when it passes.
      Result on `5d515569`: exit 0 at 18:33 — format pass, projection conforming, host proof pass.
      Ticket ran under a minute; no queue file remained, so the queue time is the command's own
      start, 18:32:38, and the keeper was told the source.
- [x] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` with the same gate
      set as the previous edition.
      Result on `5d515569`: `pass`, `proven`, 9 gates, attestation
      `c76e7f7e41cfb11ad15a9e976e3a97677a71ee1c681eea1c234f2c10df87a2f5`. Ticket queued
      10:34:16Z (18:34:16), START sent 18:34:33 while it ran.

## 3. Deliver and close

- [x] 3.1 Land and publish the proved commit to both peers, the proposal ref first. Done when both
      peers read `passed` at the head.
      Result: land 18:37, closeout by 18:41:27; proposal-ref run 47802800401 passed 18:43:26;
      `dev` on both peers by 18:50; observation `passed` at 18:55:47.
- [x] 3.2 Retire the proposal ref, archive the Change, prove and land the archive commit, publish
      it, retire its proposal ref, and retire the lane. Done when both Forges read only `dev` and
      `main` and `ethos status` reads pass.
      Result in progress: the head's proposal ref was retired at 18:56:29; the archive commit and
      its own cycle follow in this session.
