## Context

See [proposal.md](proposal.md). The move follows the successor-first cutover of the 0.2.0-beta.12,
.13 and .14 binds: bind the release in the lane, prove, publish, land, publish the accepted head.
What this release adds is the licence rule this repository has been waiting for since 2026-12-08,
and what it removes is a flag the release steps still pass.

## Goals / Non-Goals

**Goals:**

- Run every gate and lifecycle command of the repository on 0.2.0-beta.15, with 0.2.0-beta.14 kept
  as the rollback until the landing is accepted.
- Declare CC BY 4.0 in the one place the paradigm reads, with the licence's own text in `LICENSE`.
- Correct the release step that 0.2.0-beta.15 would refuse.

**Non-Goals:**

- Answering the writing-standard fix: 0.2.0-beta.15 does not carry it (line 27 of
  `docs/governance/writing-standard.md` at the tag, read 11:00), so B6 keeps waiting.
- rethinking-work's licence move, which is its own Change in that repository.
- Any guideline, specification, gate or declared command beyond step 3 of "Publish a release".
- Recording releases under `[release.upgrade_from]`: the repository binds a release, it does not
  publish one.

## Decisions

**D1 — Bind a release published about two hours earlier.** The 12-09 bind waited 48 hours; that was
a choice, not a rule. The repository's `minimum_release_age = "24h"` governs what Mise resolves from
a range; this declaration names one version by URL and checksum and resolves nothing (the 12-09
design says the same). The owner asked on 12-13 06:25 to continue when the release appears, and the
licence has waited since 12-08 through two slips. Rollback is the 0.2.0-beta.14 runtime, so a bad
bind is one `hook install` away from undone. Each row was compared with
`ethos-0.2.0-beta.15.mise.toml`, whose bytes equal the asset's published digest, and each checksum
with `SHA256SUMS`.

**D2 — One Change for the bind and the licence.** The `license` key is refused by 0.2.0-beta.14
(`RELEASE_KEYS`, read through the 12-08 answer), so the declaration can only land after the bind;
and the plan since 2026-12-08 says both licence Changes ride the Change that moves each repository
to the release carrying the rule. Splitting them would make one Change whose only effect is to wait
for the next.

**D3 — `license` under `[release]`.** DDWG has no root `pyproject.toml` or `package.json`, so this
is the place the paradigm reads; the value is the SPDX expression `CC-BY-4.0`.

**D4 — `LICENSE` carries the legal code verbatim.** Fetched from
`https://creativecommons.org/licenses/by/4.0/legalcode.txt` on 2026-12-13 11:04 (18,657 bytes,
sha256 `9ba9550a…`), stored unedited. The shorter deed is not the licence text; the repository
already tracks MIT's full text, and the change is a replacement of the same kind. Existing tags and
Releases keep MIT.

**D5 — The Skill's licence field follows the repository's.** `SKILL.md` currently declares `license:
MIT`; the Skill is part of the repository's text, so it moves with it. Changing `SKILL.md` changes
`package.toml`'s `expected_digest`, which Contributing says to take from the `skills` gate's report.

**D6 — Step 3 of "Publish a release" drops `--tag`.** 0.2.0-beta.15's Changelog (**BREAKING**) says
`ethos land --release` no longer accepts it and derives the name from the committed `VERSION`. The
step names the command without the flag and says where the name comes from, so the next release does
not meet the refusal 12-11 met in another form.

## Risks / Trade-offs

- **The release is hours old.** A withdrawn release would leave a declaration pointing at gone
  assets; `mise install --locked` would refuse and the rollback is beta.14. Mitigation: the bind is
  the last step before proof, and the runtime selection keeps the predecessor.
- **Installing a fresh runtime can leave byte code its manifest does not list**
  (`installed-image-bytecode-refuses-hook-install`, recorded by the sibling repository at beta.12).
  Mitigation: install with `-B`, compare the installed tree with the manifest, remove only `.pyc`
  and `__pycache__`, compare again before `hook install`.
- **`README.md`'s licence line is read by people who pin old tags**: the line says the current
  edition is CC BY 4.0; existing tags carry the MIT text they were released with.

## Migration Plan

The bind is reversible by activating the held 0.2.0-beta.14 runtime. The licence declaration takes
effect for editions cut after this Change; no released edition's grant changes retroactively. Should
the paradigm refuse the key at the tag, the Change stops at the preview and reports, with nothing
landed.

## Open Questions

None. B6's trigger stays open against a future release.
