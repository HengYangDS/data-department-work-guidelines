# Proposal

## Why

The five specifications hold 29 requirements with 99 scenarios in 1,091 lines (`openspec/specs/*/spec.md`
at `ddf7c322`, counted with `grep -c` and `wc -l`). Most of what they state is already owned by installed
ETHOS, a declaration, Contributing or a topic, so a maintainer meets each rule twice. They also restate
declared values such as the accepted and release branch names and the macOS runner label, keep finished
migrations as current requirements, and say two things that are not true of the repository today. The plan
that the department head approved on 2026-12-01 asks for three specifications with about ten requirements:
one each for readers, citing projects and maintainers.

## What Changes

- `guidance-discovery` keeps five promises to readers: each reader has one entry, Contributing for
  maintainers, that leads to the task map, with the urgent route first; each work duty is stated once, and
  the Changelog records its change; use is claimed only from observation; reading needs no installation and
  the Skill only routes; representative tasks are walked through the routes in editorial review.
- `publication` holds four promises to citing projects: versions follow the compatibility of duties, routes
  and commands; published history stays fixed except for the DR-0006 rewrite, now beside the promise that
  both Forges carry the same protected commit graph; an edition counts as released on a Forge only from
  that Forge's own tag, Release and checks; and, newly, citing projects are told to name a signed tag.
- `verification` keeps two promises to maintainers: installed ETHOS's full proof is the verification, and
  repository code or checks are added only for a duty that no installed check owns; review CI and protected
  CI share nothing that would let a proposal reach protected work, and code from a fork never reaches a
  local host.
- `quality` and `repository-governance` retire. In all, 27 requirements are removed and 9 added; each
  removed requirement names where its statements go: a remaining requirement, installed ETHOS, a
  declaration, Contributing, a topic, or nowhere, with the reason.
- The release steps in Contributing name the declared branch keys instead of the branch names, and
  Contributing takes up the maintainer steps that only the specifications held: recording a withdrawn
  download in the next Changelog and attaching none to a Release, the GitLab Runners' access levels and the
  checks that admit a protected Runner, the Forges' history settings, checking a changed command against its
  `--help`, and reading a changed page at the desktop width. It names the tools that maintenance needs
  besides ETHOS. Links from Contributing, from DR-0004 and DR-0006 and from the Changelog's Unreleased
  section point to the remaining specifications.
- The scenario that described the private GitLab peer's transport leaves; Contributing keeps the rule.
- Two statements that are false today leave: that the CI projection check refuses a declared Linux job or a
  Runner tag shared by review and protected jobs, and that maintenance needs only installed ETHOS, which
  becomes "verification needs only installed ETHOS, which the locked Mise configuration installs".

No work duty of members or Agents is added, altered or removed; no topic changes. The specifications are not
part of the versioned public surface, so this is not a breaking change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `guidance-discovery`: "Readers reach the owning section from one entry" and "Reading needs no
  installation and the Skill only routes" replace "Task-oriented guidance discovery" and "Reading guidance
  is independent of tool installation"; "Reader interpretation is reviewed without staged adoption theater"
  moves here unchanged from `verification`; "Semantic coverage requires editorial review" and "Governance
  and decision reading follow the reader's task" are removed. "Unique normative owner" and
  "Evidence-bounded use claim" stay as they are.
- `publication`: "Versions follow the compatibility of the public surface" replaces "Version identity
  follows SemVer compatibility"; "Published history changes only by the recorded decision" moves here from
  `repository-governance` under the same name; "An edition is released on a Forge by that Forge's own
  evidence" and "Citations name a signed release tag" are added; the other seven requirements are removed.
- `verification`: "Verification is installed ETHOS's full proof" replaces "Proof uses only installed shared
  checks"; "Review and protected CI are isolated" is added; the other three requirements are removed.
- `quality`: all six requirements are removed; the capability retires.
- `repository-governance`: all five requirements are removed; the capability retires.

## Impact

- `openspec/specs/`: three specifications with eleven requirements remain; the Purpose of `publication` and
  `verification` is rewritten to match.
- `CONTRIBUTING.md`, `docs/decisions/dr-0004-official-lifecycle.md`, `dr-0006-decided-history-rewrite.md`,
  `CHANGELOG.md` and the comment in `.config/ci/verification.toml`: links, values and the maintainer steps.
- Out of scope: moving `system/gates.toml` into the profile, which stays (design D5); the topics and the
  charter, including the topic-opening and reading-form scenarios that leave the specifications (B4); the
  private-peer markers in DR-0001 and DR-0004, which are ETHOS's redaction; the archived Changes.
