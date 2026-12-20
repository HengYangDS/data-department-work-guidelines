# Design: drop-unused-gitattributes-binary

## Context

The proposal states why the twelve overrides go. The repository tracks no file of a binary type
listed there; the only line in `.gitattributes` that acts on the current tree is
`* text=auto eol=lf`.

## Goals / Non-Goals

- Goals: `.gitattributes` holds only the rule that applies to the files the repository has.
- Non-Goals: no change to `.gitignore`, `.editorconfig`, `.config/mise/mise.lock` or any other
  file; no change to a specification or a topic.

## Decisions

- Delete the overrides rather than keep them as a list for a type nobody has committed: a
  declared item is added when its subject arrives, and an override list for absent types is
  configuration no check exercises. The previous Change kept them for types the repository
  "might receive"; that is a hypothetical future need, not a current one.
- The removal needs no separate mechanism: when a binary file is added, the same Change that
  adds it adds its one `binary` line, and Git's default for unknown types is visible in the
  diff.

## Risks / Trade-offs

- [A contributor commits a binary file without adding its override] → Git's `text=auto` only
  converts files it detects as text; a binary blob it reads wrongly as text would be the case the
  list guarded. That case returns only with the first binary file, and the file's diff shows it.

## Migration Plan

One commit removes the lines and adds the Changelog entry; reverting it restores them.
