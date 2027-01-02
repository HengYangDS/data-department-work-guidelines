## 1. Fix

- [x] 1.1 Apply the still-standing wording and structure fixes to the governance topics, the task map and the README. Done when each listed item either has its edit in its owning page or is recorded in the recheck table as already fixed, skipped with a reason, or left for the head. Met 2027-01-02: `54afa58e` edits the eight pages; the recheck table is recorded in the evidence.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-02: `mise run check` exit 0 on the head after the `filmkit` wording fix; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
