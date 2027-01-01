## 1. Record

- [x] 1.1 Update the consumer register row. Done when `architecture-publications` shows `v11.6.0`, 2027-01-01 reply in `docs/reference/consumers.md` and the Changelog carries the `Unreleased` entry naming this Change. Met 2027-01-01: `15fa14ce` changes the row's value and adds the Unreleased entry.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head. Met 2027-01-01: `mise run check` exit 0 on `15fa14ce`.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
