## Context

See proposal.md. ETHOS commit `258d183e2` (2026-10-28) left in the packaged `system/gates.toml`
only the obligations ETHOS owns for every repository, and declared its own gates, `external-links`
among them, in `system/repository-gates.toml`. A repository adds gates through a registry that
its profile names under `[proof] gate_registry`; the film repositories do so. Installed ETHOS
still ships the provider `provider.external-links`, its Lychee and its Lychee policy.

The provider runs Lychee once per configuration: the shipped policy, then the repository's
`.config/checks/lychee/lychee.toml` when it exists. The file in this repository sets `offline = true`,
`include_fragments = "anchor-only"`, `no_progress = true` and `max_retries = 0`. Offline, ETHOS
passes `--offline`, `--include-fragments=anchor-only` and `--no-progress` itself, so the file
adds nothing. Online, it re-checks every external link without the shipped policy's `github.com`
settings (two requests at a time, 250 ms apart, retries, `503` accepted). In the 10.3.0 release the
shipped policy passed and the repository file failed twice on four `503` answers from historical
GitHub blob pages, a different four each time; each page answered 200 alone.

## Goals / Non-Goals

**Goals:**

- One command for the release's live link check, from installed ETHOS, with no path resolved by
  hand.
- One Lychee policy, the shipped one.

**Non-Goals:**

- Changing what a release must check, or the quality specification.
- Adding the live check to either proof set: it needs the network.

## Decisions

- **Declare the gate in DDWG.** A repository registry is ETHOS's documented extension point, and
  a live link check is not an obligation of every repository, so this is not an ETHOS defect to
  report. The declaration follows installed ETHOS's shipped `markdown-links` gate (profile
  `repository`, the default `ethos` adapter), which binds the provider's source to the installed
  product, with the network required instead of refused. ETHOS's own declaration (profile
  `hosted`, the `lychee` adapter) binds it to `src/ethos/` in ETHOS's tree and is refused here as a
  missing gate source. Rejected: keep the direct Lychee commands, which every release must resolve
  by hand, beside a second mechanism.
- **Check the Markdown ETHOS treats as authored.** The gate reads the 32 files that
  `markdown-links` reads; the direct commands also read the 274 files of archived Changes, which
  are frozen records. Step 5 says so.
- **Remove the repository Lychee file rather than repair it.** Repairing it would copy the shipped
  policy's GitHub settings into a second place. Without it, `markdown-links` and `external-links`
  each run the shipped policy only. The online run no longer checks fragments of remote pages,
  which the shipped policy never did.
- **Read an unavailable peer from the gate's report.** The gate cannot exclude a URL. When the
  unselected peer is unavailable, each failure on its repository URL is listed as pending and
  every other failure stands, which keeps the specification's "explicitly scoped and pending".

## Risks / Trade-offs

- [A later ETHOS changes the provider or its fields] → The gate's declaration is checked by every
  proof that composes the registry; a refused field shows before any release.
- [A reader takes a blocked report with only pending peer links as a pass] → Step 5 forbids
  reporting those links as passed.
