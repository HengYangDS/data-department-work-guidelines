## 1. Fix

- [ ] 1.1 Correct the two Changelog entries against the two commit diffs. Done when each entry names the pages its own Change changed and `mise run check` passes on the commit.

## 2. Check

- [ ] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
