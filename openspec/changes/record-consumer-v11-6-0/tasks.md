## 1. Record

- [ ] 1.1 Update the consumer register row. Done when `architecture-publications` shows `v11.6.0`, 2027-01-01 reply in `docs/reference/consumers.md` and the Changelog carries the `Unreleased` entry naming this Change.

## 2. Check

- [ ] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
