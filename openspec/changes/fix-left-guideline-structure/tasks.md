## 1. Fix

- [x] 1.1 Apply the four structural edits to the charter, the task map and the human-agent page. Done when each edit is in its owning page and every edited line fits 100 columns. Met 2027-01-02: `25428fab` edits the three pages; every edited line fits 100 columns.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-02: `mise run check` exit 0 on `25428fab`; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
