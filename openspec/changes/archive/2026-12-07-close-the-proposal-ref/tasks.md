## 1. Write the step

- [x] 1.1 Add the retirement step to "Prove and land" in `CONTRIBUTING.md`: once the accepted ref is
      called delivered, derive the request with `ethos publish --retire --ref refs/heads/proposal/LANE
      --probe-remote --expect-head OID --json`, read the receipt's per-peer expected value, apply it
      with `ethos publish --retire --receipt PATH --receipt-sha256 sha256:DIGEST --apply --authorize
      --json`, and read the branch list back with `git ls-remote --heads PEER`. Done when the
      paragraph names both commands, says a proposal ref is retired only while the accepted branch
      contains its content, and says the read-back follows the apply.
      Result on `c58217df`: the paragraph carries all three; `ethos prove --host --execute --gate
      prose` passed at 14:07:59, and `markdown-links` and `openspec` passed in the same batch.
- [x] 1.2 Record the addition in `CHANGELOG.md` under Changed, saying that `.openspec.yaml` sets
      `skip_specs`. Done when the entry names the step and no convention version.
      Result on `c58217df`: the entry names `ethos publish --retire`, the three refs retired on
      2026-12-07, and `skip_specs`; it carries no convention version.

## 2. Check and prove

- [x] 2.1 Run `mise run check` on the commit that holds 1.1 and 1.2. Done when it passes.
      Result on `c58217df`: passed at 14:09:52, exit 0 — format pass, projection conforming,
      `ethos prove --host --execute` with no required gaps. Host ticket queued 14:09:04 (no START
      line sent; recorded with the keeper as gap 13152).
- [x] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` and the gate set is
      the one the previous edition carried.
      Result on `c58217df`: verdict `pass`, 9 gates, attestation
      `758b87b8485e36ec6841485d8bc8b629d0e6e6230aaa82967b372a2634cff26c`, 14:14:03 (host ticket
      queued 14:13:45, no START line; gap 13153).

## 3. Deliver and close

- [x] 3.1 Land the proved commit and publish it to both peers, the proposal ref first and then the
      accepted ref. Done when both peers read `passed` at the head.
      Result: land 14:19:20, closeout 14:23:34; the proposal ref's run 47763583135 passed 14:26:05;
      `refs/heads/dev` published to both peers by 14:32:11; `--observe-hosted` read `passed` for
      both at 14:33:00 (GitLab 21633; GitHub 47764482544 and 47763583135).
- [x] 3.2 Retire the proposal ref this Change published, with the step 1.1 adds. Done when
      `git ls-remote --heads` reads only `dev` and `main` on both Forges.
      Result: probe 14:34:22, apply 14:34:51 `pass`/`retired`; both Forges read only `dev` and
      `main` at 14:35:19. The archive commit's own publication, and the lane's retirement, follow
      as the Change's close-out after the archive.
