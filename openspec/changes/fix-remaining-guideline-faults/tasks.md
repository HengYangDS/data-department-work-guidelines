## 1. Fix

- [x] 1.1 Apply the five local edits to the delivery, communication, human-agent and data pages and the README. Done when each recheck item marked fixed in this Change has its edit in its owning page and the recheck table records the change. Met 2027-01-02: `1f5e9d4e` edits the five files; the recheck note is in the evidence.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-02: `mise run check` exit 0 on `1f5e9d4e`; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
