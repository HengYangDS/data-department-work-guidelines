## 1. Fix

- [x] 1.1 Correct the two Changelog entries against the two commit diffs. Done when each entry names the pages its own Change changed and `mise run check` passes on the commit. Met 2027-01-02: `34d1f074` rewrites the two entries; `mise run check` passes on `18f181d2`.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-02: `mise run check` exit 0 on `18f181d2`; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
