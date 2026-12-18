# /spec

Use after `/plan`.

Input:

- `02-master-plan.md`
- `00-discovery.md`
- `01-research/`

Output:

- one spec file per shard in `03-specs/`
- updated `progress.md`

## Procedure

1. Read `02-master-plan.md` and all source authority files.
2. Create one spec per shard using `templates/spec.md`.
3. Keep each spec small enough for one context window.
4. Add adjacent-spec contracts:
   - previous specs this spec consumes
   - next specs this spec must support
   - shared API/type/schema/event/style contracts
5. Assign file ownership.
6. Add validation requirements for each spec.
7. Add handoff requirements.
8. Update `progress.md`.

## Contract Rules

- Every shared contract has exactly one owner.
- Specs may consume contracts from upstream specs but must not silently redefine them.
- If two specs need the same file, define the ordering rule and exact edit zones.
- If a writer discovers a contract must change, the writer stops and returns a contract-change request.

## Acceptance checks

- Every spec has an **Acceptance checks** table before any code is written.
- **Big task** (new feature or phase, several PRs): the project owner approves the **Criterion** column. The
  orchestrator may correct *Check* and *Evidence* itself and notes the change in the PR. Changing a
  criterion is a new question to the project owner.
- **Small task** (one PR, a fix): the orchestrator writes the table itself and starts at once.

## Adverse scenarios

Use the risk examples in `templates/spec.md`. For each applicable class record the forbidden result and its observable check. Find existing coverage before adding tests. Select the earliest cheap reproduction in a pilot. Changes to the meaning of a criterion require the owner, while test details within that criterion remain with the coordinator.

## Spec Naming

Use stable, ordered names:

```text
03-specs/01-foundation.md
03-specs/02-api-contracts.md
03-specs/03-ui-flow.md
03-specs/04-tests-and-polish.md
```

Names should reflect the actual feature.

## Quality Gate

Before implementation:

- no unowned files
- no overlapping edits without explicit ordering
- no missing test plan
- every spec has its Acceptance checks table
- no vague "wire this up" language
- every spec can be handed to a separate writer agent
