## 1. Fix

- [x] 1.1 Apply the terminology choices to the governance pages, the task map and the root README. Done when each item T1, T2, T3, T8, T10, T11, T14, T16, T19 and M4/T5 has its words changed in its owning page and every edited line fits 100 columns. Met 2027-01-02: `afceb86a` applies the choices to eleven pages; `81996c61` realigns tables.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-02: `mise run check` exit 0 on `81996c61`; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
