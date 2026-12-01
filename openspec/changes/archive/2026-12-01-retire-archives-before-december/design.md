# Design

## Context

See proposal.md for why. Read at `69c215c4`:

- Current files that link into `openspec/changes/archive/` by path: DR-0004, at the full commit
  `c8599ce9`, outside the 81 copies' history; DR-0001 links an earlier decision record at
  `fad08e73`; `openspec/README.md` names the directory only. Current files that name a removed
  Change: DR-0005 (by name and as "the archived Change") and one Changelog entry
  (`rebind-ethos-alpha-21`). Searched with `rg` over the tree outside the archive.
- Other repositories under `~/projects`, searched one root at a time: none links to a DDWG archive
  path.
- The removed copies hold 20 tasks that DR-0005 withdrew, in three `tasks.md` files whose bytes at
  `v10.3.0` equal those at `69c215c4` (`git rev-parse` of each blob).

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
three `tasks.md` files are linked at `019e53b92b0657061fe2939d20707535d72d5019` on GitHub.
DR-0001 and DR-0004 pair each GitHub link with a GitLab link whose host is masked, because the
peer's address may not appear in tracked files; such a link cannot be followed, so this Change adds
none, and the commit and path identify the same bytes on either Forge.

The decided history rewrite replaces this commit. The rewrite's design treats archived text that
cites a replaced commit as resolving through the commit map, but these are current links that the
release's external link check follows. So the follow-up Change that makes `dev` track the commit
map moves the three links to the commit that replaces `019e53b9`, before the next edition.

### D3. Account for the 20 withdrawn tasks here, not in DR-0005

A decision record holds reasons, not task status, so DR-0005 only rebinds its links. This table
accounts for all 20, from the later Changes' proposals and task lists:

| Task | Withdrawn for | What happened after |
| --- | --- | --- |
| `native-document-quality` 2.8 | ETHOS paradigm migration | Superseded: DDWG binds released ETHOS (beta.12) and `ethos status` passes when run with an actor |
| 2.33 (in-repo) | Shared quality floor | Delivered by `retire-maintenance-toolkit` (2026-10-29): installed ETHOS runs every check |
| 2.38, 2.45, 2.45.2 | Public ETHOS supply, peer configuration and per-platform locks | In parts: GitHub's supply and jobs by `hosted-ethos-supply` (2026-10-26); GitLab's Windows ARM64 job by `qualify-gitlab-windows-arm64` (2026-10-31); GitLab's other jobs observed by later rebinds, such as `rebind-ethos-alpha-29` (2026-11-04); the offline consumers superseded when `retire-maintenance-toolkit` removed the offline bundle; Windows dropped by `drop-windows-from-the-supply` (2026-11-25) |
| 2.46, 2.46.3 | Retiring `tools/` and the Node package | Delivered by `retire-maintenance-toolkit` |
| 2.46.2 | Release validation through ETHOS commands | Superseded: `retire-maintenance-toolkit` stopped verifying Changelog comparison links and tag coverage |
| 3.1, 3.2 | Local floor and cold offline acceptance | Superseded: the offline bundle was removed by `retire-maintenance-toolkit` |
| 3.3, 3.3.1, 3.3.2, 3.3.3 | Frozen shared ETHOS accepted at DDWG, AIGW, Proxy | Superseded: DDWG binds published ETHOS releases; other adopters accept their own |
| 3.4 | Publish v8.0.0 | Delivered by `cut-release-8-0-0` (2026-11-01): `v8.0.0` exists on both Forges |
| 3.13 | Each peer's signed graph and CI | Delivered at each later release on both Forges |
| `rebind-ethos-alpha-21` 2.2 | GitLab Windows ARM64 job | Delivered by `qualify-gitlab-windows-arm64` (2026-10-31), then superseded by dropping Windows |
| `retire-maintenance-toolkit` 3.2 | Observe GitLab proposal pipelines | Superseded: later Changes observe them, such as `rebind-ethos-alpha-29` (2026-11-04) |
| 2.40 | Reader routes walked on delivered source | Open: no later Change records the walk-through |
| 3.5 | Close the original-duty and reader review | Open in its reader part; the duty part was replaced by the current-duty review (2.44, done) |

The two open tasks stay open for a later Change on reader routes; this Change does not carry them
out.

## Risks / Trade-offs

- [A reader looks for an archived Change in the tree] → `openspec/README.md` keeps naming the
  directory; Git keeps the bytes, and `v10.3.0` holds 79 of the copies.
- [A later Change wants an earlier design as context] → It reads it at a tag or commit, as ETHOS
  already tells Agents not to bulk-load archives.
- Trade-off: 363 files and about 720 KB leave the tree, in exchange for history being one Git
  command away instead of one directory away.
