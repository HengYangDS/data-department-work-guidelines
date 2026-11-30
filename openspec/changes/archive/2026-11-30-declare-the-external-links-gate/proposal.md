## Why

Step 5 of the release procedure in `CONTRIBUTING.md` checks the published edition's external links
with two direct Lychee commands, one per policy, and adds a whole-inventory observation through
`ethos prove --host --execute --gate external-links`. On 2026-10-28 ETHOS moved that gate out of
the registry it ships to every repository and into its own, so installed ETHOS 0.2.0-beta.12
refuses it as an unknown proof gate; the 10.3.0 release on 2026-11-30 met this. In the same
release the direct command with the repository's Lychee file failed twice on GitHub's `503`
answers, while the shipped policy passed. Each release must also resolve the Lychee binary and
policy paths by hand. The department head decided on 2026-11-30 to open a Change for it.

## What Changes

- Declare the `external-links` gate in a repository gate registry, `system/gates.toml`, which
  `.ethos/profile.toml` names. It runs installed ETHOS's provider and stays out of both proof
  sets.
- Remove `.config/checks/lychee/lychee.toml`, so each link gate runs the shipped Lychee policy
  only.
- Step 5 runs the gate alone, in place of the two direct commands, and says how to treat failures
  on the unselected peer. The setup section says to run the gate once when a Change moves the
  locked ETHOS release.
- The release check therefore reads the Markdown that installed ETHOS treats as authored, which
  leaves out archived Changes, accepts a `503` answer as temporary unavailability, and no longer
  checks fragments on remote pages. Design records each as a decision.
- `docs/governance/checks-and-ci.md` and `docs/governance/configuration.md` name the declared gate
  and the shipped Lychee policy.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `verification`: "Proof uses only installed shared checks" lets a repository gate registry
  declare, outside both proof sets, a gate on an installed provider for a duty that no shared
  check owns.
- `quality`: "Live links qualify the published edition" names the declared gate, its policy and
  its input, and a `503` answer.

## Impact

`.ethos/profile.toml`, the new `system/gates.toml`, the removed `.config/checks/lychee/lychee.toml`,
`CONTRIBUTING.md`, two governance pages, two specifications and `CHANGELOG.md`. No guidance page
or rule for members changes. The next release follows the new step 5.
