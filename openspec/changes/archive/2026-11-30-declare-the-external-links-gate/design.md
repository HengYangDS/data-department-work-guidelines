## Context

See proposal.md. ETHOS commit `258d183e2` (2026-10-28) left in the packaged `system/gates.toml`
only the obligations ETHOS owns for every repository, and declared its own gates, `external-links`
among them, in `system/repository-gates.toml`. A repository adds gates through a registry that
its profile names under `[proof] gate_registry`; the film repositories do so. Installed ETHOS
still ships the provider `provider.external-links`, its Lychee and its Lychee policy.

The provider runs Lychee once per configuration: the shipped policy, then the repository's
`.config/checks/lychee/lychee.toml` when it exists. The file in this repository sets
`offline = true`, `include_fragments = "anchor-only"`, `no_progress = true` and `max_retries = 0`.
Offline, ETHOS passes `--offline`, `--include-fragments=anchor-only` and `--no-progress` itself,
and retries do not apply, so the file adds nothing to `markdown-links`. Online, it adds fragment
checks on remote pages and turns retries off, and it has neither the shipped policy's accepted
status codes, which include `503`, nor its limits for `github.com` (two requests at a time, 250 ms
apart). In the 10.3.0 release the shipped policy passed, and the repository file failed twice on
four `503` answers from historical GitHub blob pages; the set of pages differed between the runs.
Each page answered 200 when fetched alone, and a run one request at a time passed.

## Goals / Non-Goals

**Goals:**

- One command for the release's live link check, from installed ETHOS, with no path resolved by
  hand.
- One Lychee policy, the shipped one.

**Non-Goals:**

- Adding the live check to either proof set: it needs the network.
- Changing a guidance page or a rule for members.

## Decisions

- **Declare the gate in DDWG.** A repository registry is ETHOS's documented extension point, and
  a live link check is not an obligation of every repository, so this is not an ETHOS defect to
  report. The verification requirement that the profile declare no proof gates is narrowed to
  "no gate in either proof set", and a registry may hold a gate on an installed provider for a
  duty no shared check owns; release link qualification is such a duty since `258d183e2`. The
  declaration follows installed ETHOS's shipped `markdown-links` gate (profile `repository`,
  adapter `ethos`), which binds the provider's source to the installed product, with the network
  required instead of refused. ETHOS's own declaration (profile `hosted`, adapter `lychee`) binds
  it to `src/ethos/` in ETHOS's tree and is refused here as a missing gate source. Rejected: keep
  the direct Lychee commands, which every release must resolve by hand, beside a second mechanism.
- **Remove the repository Lychee file rather than repair it.** Repairing it would copy the shipped
  policy's status codes and GitHub limits into a second place.
- **Check the Markdown that ETHOS treats as authored.** The gate reads the files that
  `markdown-links` reads, 29 at `019e53b9`; the direct commands also read the 274 files of
  archived Changes. Archived Changes are frozen records: a broken link in one cannot be repaired
  without rewriting the record. Two of the five distinct URLs that failed with `503` in 10.3.0 were
  in an archived Change; the other three are in decision records, which the gate still reads.
  Trade-off: a link that rots in an archived Change is no longer reported.
- **Accept a `503` answer.** The shipped policy accepts it for every site as temporary
  unavailability, not a broken link; a `404` or another rejected status still fails. Trade-off: a
  peer that answers `503` during the check passes it; step 5's checks of the peer's refs, Release
  object and CI still observe the peer directly.
- **Stop checking fragments on remote pages.** The shipped policy never checked them, and local
  fragments stay checked offline by `markdown-links`. Trade-off: a link to a heading that a remote
  page has renamed is no longer reported.
- **Treat the unselected peer as out of scope.** The gate cannot exclude a URL. Every failure on
  the unselected peer's repository URL is listed as pending in the existing Change, never as
  passed, and does not block the release, as the specification already requires.

## Risks / Trade-offs

- [A later ETHOS renames or removes `provider.external-links`] → ETHOS checks a gate's provider
  against its catalog only when the gate is selected, and no proof set selects this one, so no
  proof would report it. The setup section asks a Change that moves the locked ETHOS release to
  run the gate once; otherwise the release's own run refuses it before acceptance.
- [A reader takes a blocked report with only pending peer links as a pass] → Step 5 forbids
  reporting those links as passed.
