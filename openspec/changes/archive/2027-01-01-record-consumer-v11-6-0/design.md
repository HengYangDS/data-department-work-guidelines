# Design

## Context

See [proposal.md](proposal.md). The release guide's step 5 asks each consumer whose pin moves to
take the new tag; the architecture-publications session replied on 2027-01-01 that it did, with
its commit `e14bb655`, CI runs 53137089656 and 53137089546, and that DDWG can change the
registered value.

## Goals / Non-Goals

**Goals:**

- The register row shows the last observed pin `v11.6.0`, 2027-01-01 reply.

**Non-Goals:**

- Checking the consumer's repository; the register says its pin lives in the consumer's own
  rules file, not read here, so the row takes the maintainer's report.

## Decisions

### 1. Record the reply, not a read of the consumer

The register's own rule is that the row is the last observation and the pin lives in the
consumer's own rules file. The observation is the maintainer session's reply.

## Risks / Trade-offs

- The consumer could move again before the next release → the row stays a dated observation.
