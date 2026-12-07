## 1. Write the read-back

- [ ] 1.1 Add one clause to step 5 of "Publish a release" in `CONTRIBUTING.md`: after the landed
      lane and temporary refs are retired, read `git ls-remote --heads PEER` and
      `git ls-remote --tags PEER` and confirm the peer carries only the accepted and release
      branches and the edition's tags. Done when the clause names both lists and says what the peer
      should show afterwards, and no other step of the section changes.
- [ ] 1.2 Record the addition in `CHANGELOG.md` under Changed, saying that `.openspec.yaml` sets
      `skip_specs`. Done when the entry names the read-back and no convention version.

## 2. Check and prove

- [ ] 2.1 Run `mise run check` on the commit that holds 1.1 and 1.2. Done when it passes.
- [ ] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` with the same gate
      set as the previous edition.

## 3. Deliver and close

- [ ] 3.1 Land and publish the proved commit to both peers, the proposal ref first. Done when both
      peers read `passed` at the head.
- [ ] 3.2 Retire the proposal ref, archive the Change, prove and land the archive commit, publish
      it, retire its proposal ref, and retire the lane. Done when both Forges read only `dev` and
      `main` and `ethos status` reads pass.
