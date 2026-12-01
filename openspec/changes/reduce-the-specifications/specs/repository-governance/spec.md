## REMOVED Requirements

### Requirement: Repository reuse rights have one MIT grant

**Reason**: `LICENSE` grants the rights, and installed ETHOS's license check holds the repository's license
metadata to it. Its scenarios on the retired private package and a draft license are history.
**Migration**: None.

### Requirement: Contributor exclusions travel with source

**Reason**: `.gitignore` declares the exclusions and travels with every clone.
**Migration**: None.

### Requirement: Publication peers preserve the governed commit graph

**Reason**: Its promise to citing projects joins "Published history changes only by the recorded
decision" in `publication`. Installed ETHOS advances the peers' refs by fast-forward, as
`.ethos/release.toml` declares, and Contributing records the Forges' history settings.
**Migration**: None.

### Requirement: DDWG selects native source and branch parameters

**Reason**: Installed ETHOS fixes the branch roles, the publication routes and the admission of release
tags; `.ethos/release.toml` and `.config/ci/verification.toml` declare the peers, the tag pattern and the
accepted and release branches; Contributing holds the change procedure.
**Migration**: None.

### Requirement: Published history changes only by the recorded decision

**Reason**: It is a promise to citing projects. It moves to `publication` under the same name, beside the
commit-graph promise, with the branches named by their roles.
**Migration**: Links to it point to `openspec/specs/publication/spec.md`.
