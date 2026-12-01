# Design

## Context

See proposal.md for why. Read at `69c215c4`:

- Current files that link into `openspec/changes/archive/` by path: DR-0001 and DR-0004, both at
  full commits outside the 81 copies' history (`fad08e73`, `c8599ce9`); `openspec/README.md`
  names the directory only. Current files that name a removed Change: DR-0005 (by name and as "the
  archived Change") and one Changelog entry (`rebind-ethos-alpha-21`). Searched with `rg` over the
  tree outside the archive.
- Other repositories under `~/projects`, searched one root at a time: none links to a DDWG archive
  path.
- The removed copies hold 20 tasks that DR-0005 withdrew, in three `tasks.md` files whose bytes at
  `v10.3.0` equal those at `69c215c4` (`git rev-parse` of each blob).
- A throwaway clone with the 81 copies removed passed the eight fast gates: `source-format`,
  `markdown-lint`, `prose`, `openspec`, `markdown-links`, `docs-registry`, `schemas` and
  `config-quality`.

## Goals / Non-Goals

**Goals:** the current tree keeps only the December archive; every obligation and citation the
removed copies carried still resolves.

**Non-Goals:** a retention rule for later archives; changing any requirement, guideline or
decision other than DR-0005's evidence section.

## Decisions

### D1. Select by the department head's date, check by consumers

The department head chose the boundary: archived before 2026-12-01. ETHOS's contract says age alone
is not a reason to retire, so each copy was checked for its consumers (Context) before it was
selected. None has a consumer that the rebinding of DR-0005 does not serve.

### D2. Rebind DR-0005 at the full commit of `v10.3.0`

The governance page asks historical links to name the full ancestor commit and exact path. The
three `tasks.md` files are linked at `019e53b92b0657061fe2939d20707535d72d5019` on GitHub; the
GitLab peer's address may not appear in tracked files, so its link is left out and the commit and
path identify the bytes on either Forge. If the decided history rewrite runs, this commit is
replaced; its counterpart resolves through the commit map that the requirement "Published history
changes only by the recorded decision" asks for, and the tag `v10.3.0` keeps the same tree.

### D3. Account for the 20 withdrawn tasks here, not in DR-0005

A decision record holds reasons, not task status. DR-0005 gains one sentence naming the work no
later Change took up; this table accounts for all 20, from the later Changes' proposals:

| Task | Withdrawn for | What happened after |
| --- | --- | --- |
| `native-document-quality` 2.8 | ETHOS paradigm migration | Superseded: DDWG binds released ETHOS (beta.12) and `ethos status` passes |
| 2.33 (in-repo) | Shared quality floor | Delivered by `retire-maintenance-toolkit` (2026-10-30): installed ETHOS runs every check |
| 2.38, 2.45, 2.45.2 | Public ETHOS supply and per-platform locks | Delivered by `hosted-ethos-supply` (2026-10-26); Windows dropped by the owner's decision of 2026-11-25 |
| 2.46, 2.46.2, 2.46.3 | Retiring `tools/` and the Node package | Delivered by `retire-maintenance-toolkit` |
| 3.1, 3.2 | Local floor and cold offline acceptance | Superseded: the offline bundle was removed by `retire-maintenance-toolkit` |
| 3.3, 3.3.1, 3.3.2, 3.3.3 | Frozen shared ETHOS accepted at DDWG, AIGW, Proxy | Superseded: DDWG binds published ETHOS releases; other adopters accept their own |
| 3.4 | Publish v8.0.0 | Delivered: `v8.0.0` exists on both Forges |
| 3.13 | Each peer's signed graph and CI | Delivered at each later release on both Forges |
| `rebind-ethos-alpha-21` 2.2 | GitLab Windows ARM64 job | Delivered by `qualify-gitlab-windows-arm64` (2026-10-31), then superseded by dropping Windows |
| `retire-maintenance-toolkit` 3.2 | Observe GitLab proposal pipelines | Superseded: GitLab pipelines are observed at every landing since |
| 2.40 | Reader routes walked on delivered source | Open: no later Change records the walk-through |
| 3.5 | Close the original-duty and reader review | Open in its reader part; the duty part was replaced by the current-duty review (2.44, done) |

The two open tasks belong to the reader-route work that the expert committee of 2026-12-01 put
first in its roadmap; this Change does not carry them out.

## Risks / Trade-offs

- [A reader looks for an archived Change in the tree] → `openspec/README.md` keeps naming the
  directory; Git and every tag up to `v10.3.0` keep the bytes.
- [A later Change wants an earlier design as context] → It reads it at a tag or commit, as ETHOS
  already tells Agents not to bulk-load archives.
- Trade-off: 363 files and about 720 KB leave the tree, in exchange for history being one Git
  command away instead of one directory away.
