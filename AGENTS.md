# Agent instructions

## Issue conventions

When filing an agent task, include the six Agent Task fields in this order, including in issues created through the CLI or API:

1. Acceptance criteria
2. Commercial status
3. Data classes (select the highest applicable class)
4. Explicit non-goals
5. Files and paths in scope
6. Verification command

Before execution, apply exactly one label from each axis:

- Class: `class:feat`, `class:bug`, `class:chore`, `class:spike`, or `class:migration`.
- Risk: `risk:r0`, `risk:r1`, or `risk:r2`.
- Permission: `perm:read-only`, `perm:repo-write`, or `perm:human-approved`.

Get explicit approval before any action that requires `perm:human-approved`. Run `risk:r2` work with human supervision.
Follow any repository-specific requirements in addition to these conventions.
