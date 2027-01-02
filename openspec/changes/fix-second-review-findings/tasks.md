## 1. Fix

- [x] 1.1 Apply the eleven edits to the five governance pages and the Changelog. Done when each review finding has its edit in its owning page, every edited line fits 100 columns, and the review note records the outcome. Met 2027-01-02: `5547afb2` edits the five pages and the Changelog; data table aligned; `8b709a9f`; the review note is in the evidence.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-02: `mise run check` exit 0 on `8b709a9f`; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
