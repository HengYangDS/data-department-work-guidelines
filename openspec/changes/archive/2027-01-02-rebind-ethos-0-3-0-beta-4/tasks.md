## 1. Rebind

- [x] 1.1 Move the pin to 0.3.0-beta.4, regenerate the lock, rebind the runtime and apply any generated projection drift. Done when `.config/mise/config.toml` and `mise.lock` name 0.3.0-beta.4, `ethos hook install` selected it, and the CHANGELOG has the Unreleased entry.

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the commit it names and `ethos prove --readiness --execute` passes on that head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
and GitHub publication; the GitLab publish follows once the host is reachable.
