---
subject: data-department-work-guidelines:retire-superseded-downloads
role: how-to
state: canonical
relations:
  canonical_for: retiring superseded downloads
---

# Retire superseded downloads

When a release qualifies on a Forge and supersedes its predecessor, retire the packages that no
retained source or current CI consumes, keeping the preceding version for a rollback of current CI.
First inventory the Forge's exact package, asset, and CI record IDs, versions, digests, release
links, active jobs, and open proposal refs with their consumers, and keep anything current, needed
for a rollback, owned by another lane, or of unknown owner. Freeze the deletion set as exact
identifiers, taking CI records only by commits that are proper ancestors of the release commit,
never by age. Re-read each item just before changing it, stop if its identity or consumer changed,
and remove only those identifiers through the API with closed input, no prompts, and a deadline,
never a signed tag or asset bytes; a withdrawn download loses its link and gains a dated withdrawal
notice that keeps the original notes, and the next edition's Changelog records the withdrawal. Then
re-read the inventory and retained digests, confirm the retired resources are gone, keep the
evidence with the Change, and report reclaimed storage only once the provider shows it.
