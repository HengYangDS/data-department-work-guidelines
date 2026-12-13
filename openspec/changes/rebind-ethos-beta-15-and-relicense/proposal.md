## Why

ETHOS 0.2.0-beta.15 was tagged `v0.2.0-beta.15` on 2026-12-13 at 10:57 CST and published at 02:51
UTC (`gh release view v0.2.0-beta.15 --repo HengYangDS/ethos`, read 2026-12-13 11:00). It carries
Change `declared-license-grant` (`e49d54d6c` is an ancestor of the tag, checked 11:00), which reads
one declared licence expression and no longer restricts the licence's kind; 0.2.0-beta.14 refuses
the `license` key under `[release]`. The department head decided on 2026-12-03 that DDWG moves to CC
BY 4.0 for future editions (his words 「同意改许可，此为正式决定」), and both licence Changes were to ride the
Change that moves each repository to the first release carrying the rule. On 2026-12-13 06:25 he
said 「等 beta.15 出来后，我们再继续往下做」.

The release also removes `--tag` from `ethos land --release` (its Changelog's **BREAKING** entry,
read 11:00); `CONTRIBUTING.md` step 3 passes it (line 169), so the step as written would now be
refused.

## What Changes

- Replace the 0.2.0-beta.14 declaration in `.config/mise/config.toml` with the rows of
  `ethos-0.2.0-beta.15.mise.toml` (three platforms, `http:ethos` table form), and lock it again with
  native `mise lock`.
- Bind the repository family to the 0.2.0-beta.15 runtime through the locked console's
  `hook install`, keeping 0.2.0-beta.14 as the rollback.
- Check both generated pipelines with `ethos lane project --check`; apply the preview only for the
  drift it reports.
- **BREAKING** for this repository's own release procedure: step 3 of "Publish a release" no longer
  passes `--tag`, because 0.2.0-beta.15 refuses it and derives the tag name from the committed
  `VERSION`.
- Declare the licence in the one place the paradigm reads for a repository without a root manifest:
  `license = "CC-BY-4.0"` under `[release]` in `.ethos/release.toml`.
- Replace the MIT text in `LICENSE` with the CC BY 4.0 legal code, and change `README.md`'s licence
  line to link it and name the licence.
- Change the Skill's `license:` field in `.agents/skills/data-department-work/SKILL.md` to
  `CC-BY-4.0`, and recompute `expected_digest` in its `package.toml` from the `skills` gate.
- Record the move under `Unreleased` in `CHANGELOG.md`, and correct the earlier entry that names the
  release this repository runs.

Out of scope: the guidelines and every rule they state; the specifications; the gates; the
writing-standard fix, which 0.2.0-beta.15 does not carry (`docs/governance/writing-standard.md` line
27 at the tag still reads "who is responsible", read 11:00), so B6 keeps waiting; rethinking-work's
own licence Change, which is its own Change in that repository; and existing tags and Releases,
which keep MIT.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` (guidance-discovery, publication, verification) was searched for licence,
MIT, CC BY, Mise, the pinned release, the release steps and upgrades. The verification requirement
"Verification is installed ETHOS's full proof" names the locked Mise configuration and no release or
licence; the publication requirements name the peers and their history; no requirement touches the
licence, the tool supply or the release steps. `.openspec.yaml` therefore sets `skip_specs: true`,
and this is what was searched.

## Duties

None. The acts are moving the locked ETHOS release, declaring the repository's licence, and
correcting a release step. The rules on them, all of them: Set up and Check in `CONTRIBUTING.md`
(whose `mise run bootstrap` installs the locked release, and whose Check runs `external-links` once
on a Change that moves it); "Publish a release" step 3, which this Change corrects; and the
verification requirement "Verification is installed ETHOS's full proof". The charter and the topics
under `docs/` hold no rule on licences, the tool supply or the release procedure (searched for
licence, MIT, CC BY, Mise, the ETHOS release and upgrade). These bind the repository's maintainer,
not members or Agents doing Data Department work, and this Change follows them without altering
them. The one restriction this Change removes for the repository's own files — the licence's kind —
was never a rule stated in `docs/`.

## Impact

`.config/mise/config.toml`, `.config/mise/mise.lock`, `.ethos/release.toml`, `LICENSE`,
`README.md`, `.agents/skills/data-department-work/SKILL.md` and `package.toml`, `CONTRIBUTING.md`,
`CHANGELOG.md`, and the repository family's runtime selection. The guidelines, the Skill's routing
behaviour and the declared peers stay as they are. `tasks.md` is the sole progress ledger.
