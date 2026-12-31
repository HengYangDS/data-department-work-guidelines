---
subject: data-department-work-guidelines:retire-superseded-downloads
role: how-to
state: canonical
relations: {}
---

# Retire superseded downloads

A maintainer runs these steps once a release exists on a Forge and supersedes its predecessor;
they end when [Confirm and report](#confirm-and-report) confirms the frozen identifiers are
gone. Removal from a Forge cannot be undone: a withdrawn download loses its link and gains a
dated withdrawal notice that keeps the original notes, and the next edition's Changelog
records the withdrawal.

## Inventory

List the Forge's exact package, asset, and CI record IDs, versions, digests, release links,
active jobs, and open proposal refs with their consumers. Keep anything that the retained
source or current CI consumes, that a rollback of current CI needs, that another lane owns, or
whose owner is unknown.

## Freeze the deletion set

Write the set as exact identifiers. Take CI records only by commits that are proper ancestors
of the release commit, never by age.

## Remove the frozen identifiers

Remove them through the Forge's API (`gh api -X DELETE` on GitHub or `glab api -X DELETE` on
GitLab) at `API_PATH` for each item, with closed input, no prompts, and a deadline. Re-read
each item just before changing it, and stop if its identity or consumer changed. Never remove
a signed tag, a Release's notes, or the bytes of a download that stays.

## Confirm and report

Re-read the inventory and retained digests, confirm the retired resources are gone, and keep
the evidence with the Change. Report reclaimed storage only once the provider shows it.
