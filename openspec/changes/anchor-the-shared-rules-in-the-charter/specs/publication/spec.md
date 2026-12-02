## MODIFIED Requirements

### Requirement: Versions follow the compatibility of the public surface

The public surface is normative duties, stable member and Agent routes, and
contributor commands. Incompatible changes to it SHALL increment major,
compatible additions or deprecations minor, and compatible fixes patch. The
official Change SHALL review compatibility rather than infer it from formatting.

#### Scenario: A documented contributor command is retired

- **WHEN** a Change retires a documented contributor command
- **THEN** the official Change identifies the compatibility break and the next
  release takes a major increment
- **AND THEN** the migration guidance names the replacing command.

#### Scenario: A section moves

- **WHEN** a Change moves a section that a stable route reaches
- **THEN** the old heading stays with one line that points to the new place
- **AND** the Changelog lists the moved anchor
- **AND THEN** the move alone does not take a major increment.
