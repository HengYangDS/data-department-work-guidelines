## 1. Guidance

- [x] 1.1 Add the paragraph to "Prove and land" in `CONTRIBUTING.md`: GitHub's accepted branch
      requires its check on the exact commit; a commit the branch has not carried has no such
      check, so its first publication is refused with `GH006` and the run never starts; the same
      head is published to `refs/heads/proposal/LANE` first, that run is read until it ends, and
      then the accepted ref is published, both through `ethos publish`. Done when the paragraph
      quotes the refusal, names both refs, says the check name belongs to the workflow, and says
      no manual push answers it.
- [x] 1.2 Record the change under Changed in the Changelog, naming `skip_specs` because no
      requirement changes. Done when the repository check passes. Result on `74f2508e`:
      `mise run check` passed, format and projection clean, and the host proof's gates reported
      no gap, 2026-12-05 23:00:25 CST under a host-admission ticket queued 22:59:35.

## 2. Verification

- [ ] 2.1 Prove the lane head with the full proof and land it on `dev`; done when `dev` carries it
      on both peers and `ethos publish --observe-hosted` reads `passed` for both.
