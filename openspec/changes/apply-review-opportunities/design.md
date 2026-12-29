# Design

## Context

See `proposal.md` — Why. Each edit is one sentence beside the existing owner.

## Goals / Non-Goals

**Goals:**

- State the pin-to-URL relation where the URL sits.
- Name the placeholder convention at the identifiers list.
- Let the verification requirement own the expiry condition.

**Non-Goals:**

- Changing the ETHOS pin, the CI files, or any gate.
- Fixing ETHOS product schema or generated CI output.

## Decisions

### 1. The DR README names the pin once

The sentence reads "The tag in that link is the ETHOS pin in the Mise
configuration (`.config/mise/config.toml`); move both together." The pin
stays the owner; the link is a reader aid.

### 2. The identifiers list states the same-edit rule

"A command that introduces a new uppercase value adds its bullet here in the
same edit." This matches the risk the Change design of
`apply-second-review-findings` named.

### 3. The gate comment points at the requirement

The last comment line names the verification specification for the expiry
condition and says both proof sets list the gate while it holds. The registry
keeps the current value, the requirement keeps the rule.

## Risks / Trade-offs

- A TOML comment cannot link, so the path is plain text; the registry and the
  specification sit in the same tree and are checked by the repository check.
