## 1. Write the step

- [ ] 1.1 Add the retirement step to "Prove and land" in `CONTRIBUTING.md`: once the accepted ref is
      called delivered, derive the request with `ethos publish --retire --ref refs/heads/proposal/LANE
      --probe-remote --expect-head OID --json`, read the receipt's per-peer expected value, apply it
      with `ethos publish --retire --receipt PATH --receipt-sha256 sha256:DIGEST --apply --authorize
      --json`, and read the branch list back with `git ls-remote --heads PEER`. Done when the
      paragraph names both commands, says a proposal ref is retired only while the accepted branch
      contains its content, and says the read-back follows the apply.
- [ ] 1.2 Record the addition in `CHANGELOG.md` under Changed, saying that `.openspec.yaml` sets
      `skip_specs`. Done when the entry names the step and no convention version.

## 2. Check and prove

- [ ] 2.1 Run `mise run check` on the commit that holds 1.1 and 1.2. Done when it passes.
- [ ] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` and the gate set is
      the one the previous edition carried.

## 3. Deliver and close

- [ ] 3.1 Land the proved commit and publish it to both peers, the proposal ref first and then the
      accepted ref. Done when both peers read `passed` at the head.
- [ ] 3.2 Retire this Change's own proposal refs with the step 1.1 adds, then archive the Change and
      retire the lane. Done when `git ls-remote --heads` reads only `dev` and `main` on both Forges
      and the lane is gone.
