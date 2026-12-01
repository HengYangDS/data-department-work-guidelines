## REMOVED Requirements

### Requirement: Live links qualify the published edition

**Reason**: Its release rule joins "An edition is released on a Forge by that Forge's own evidence" in
`publication`. Installed ETHOS keeps source link checks offline and ships the Lychee policy that counts a
`503` as temporary and fails a `404`; `system/gates.toml` declares the `external-links` gate; the release
step in Contributing runs it and keeps failures on the unselected peer's URL pending.
**Migration**: None.

### Requirement: Local references resolve to delivered source

**Reason**: Installed ETHOS's `markdown-links` check resolves each local reference against the delivered
source, so local state cannot hide a broken link.
**Migration**: None.

### Requirement: Configuration placement follows native ownership

**Reason**: Installed ETHOS fixes where each check's configuration lives, refuses configuration at the
repository root, and runs each check with its shipped policy; the repository adds only its Vale increment
and its CI projection policy under `.config/checks/`. The scenario that named concern-local Prettier and
Lychee files described files the repository no longer has.
**Migration**: None.

### Requirement: Native selected inputs retain literal identity

**Reason**: Installed ETHOS's gate adapters select their inputs from the tracked source and keep literal
file names and preserved examples.
**Migration**: None.

### Requirement: DDWG source selects one English reader corpus

**Reason**: `.ethos/profile.toml` declares the topics as the normative sources, "Unique normative owner"
gives each duty one owner, Contributing asks for new text in English with the department's terms and for
a changed page's meaning to be read against communication and its topic, and the task map says that
historical sources are context, not current rules.
**Migration**: None.

### Requirement: Installed prose checks govern English and department terms

**Reason**: Installed ETHOS's `prose` check runs Vale with its shipped style and fails on its errors;
`.config/checks/vale/vale.ini` and its vocabulary add the department's terms.
**Migration**: None.
