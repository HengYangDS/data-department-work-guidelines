---
subject: data-department-work-guidelines:release-consumers
role: reference
state: canonical
relations: {}
---

# Release consumers

Purpose: name the projects known to cite a Data Department release, so the release procedure can
tell each one and move the installed Skill. Each project's own rules remain the authority for the
tag it follows; this page only records where to look and what was last observed.

| Project                     | Where its pin lives               | Last observed                  | Who updates it            |
| --------------------------- | --------------------------------- | ------------------------------ | ------------------------- |
| `architecture-publications` | its own rules file, not read here | `v11.4.0`, 2026-12-31 readback | that project's maintainer |

A row's value is the last observation, not a current guarantee: re-read the project before
changing it. Add a project only after its own rules are read and shown to cite a release tag, and
remove a row when the project stops citing one.

`ddwg-film` was removed on 2026-12-31: its session reported that it pins a commit and per-file
hashes in its own source manifest, not a release tag, so it is not a consumer of a release and
moving to an edition is its own Change.
