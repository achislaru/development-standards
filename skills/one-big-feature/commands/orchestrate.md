# /orchestrate

Use this command first.

Input: the user's feature request.

Output:

- `.agent/one-big-feature/<feature-slug>/00-discovery.md`
- `.agent/one-big-feature/<feature-slug>/01-research/*.md`
- `.agent/one-big-feature/<feature-slug>/progress.md`

## Development Standards 2.0

Read `commands/standards.md`. Capture task acceptance time, owner, risk category and exact integration target before assigning work. Check existing tasks to avoid duplicated effort. A separate CTO council handles system-wide changes and does not replace the project advisor or judge.

## Procedure

1. Create a stable feature slug from the request.
2. Create `.agent/one-big-feature/<feature-slug>/` with `01-research/`, `03-specs/`, `04-implementation/`, and `05-reviews/`.
3. Inspect the repo:
   - `git status`
   - README and contributor docs
   - package/dependency files
   - existing tests
   - relevant source files
   - existing architecture or design docs
4. Ask discovery questions before planning. Prefer specific, decision-forcing questions.
5. Only ask the human for decisions that cannot be resolved by repo inspection or public documentation.
6. Research relevant technical areas. Use primary docs for framework/API facts and the repo's existing patterns for implementation style.
7. Write `00-discovery.md` using `templates/discovery.md`.
8. Write one research file per domain using `templates/research.md`.
9. Write or update `progress.md` using `templates/progress.md`.

## Discovery Checklist

Cover every category that applies:

- product goal
- user flows
- non-goals
- auth and permissions
- data model
- APIs and integrations
- UI surfaces and responsive behavior
- migrations and backwards compatibility
- security and privacy
- performance and scale
- analytics/logging/observability
- rollout strategy
- testing expectations
- deployment/runtime constraints
- human approval gates

## Completeness Gate

Before ending `/orchestrate`, ask:

```text
Could a planner agent read only these discovery and research files and produce a correct implementation plan without guessing?
```

If no, continue asking questions or researching.

## One operational coordinator per Orca project (2026-12-18)

For a project assigned to an Orca bot, the project bot in its designated coordination
chat owns Duty. It alone assigns work across lanes, changes priorities, handles
merge_ready and the integration queue, and takes decisions to the owner. The Lead
role below is a technical planning role within that workflow. It advises Duty.
Existing approval, review, merge and release permissions still apply.

1. Check the workspace owner, coordination chat and existing work before dispatch.
   Keep one item per outcome. Other chats and former coordinators forward requests
   to that chat. They may finish explicitly assigned technical work.
2. When taking over, record open decisions, outstanding promises, tasks, PRs,
   merge order, monitors and their owners. Notify each live lane once and verify
   its acknowledgement. Preserve running work and parent-child relationships.
   A workspace assignment alone does not confirm that the handoff was received.
3. Send questions, blockers and ready work to the designated chat. Global monitors
   alert the project bot once per incident. Escalate to the owner if the bot is
   unavailable or an owner decision is missing. Do not duplicate open questions.
4. On a coordinator change, stop new assignments from the outgoing coordinator,
   record the successor and the cutover in the project item, and verify one live
   report reaches the successor. Keep local chat IDs out of shared project docs.

## Duty and technical Lead for a big task

- **Duty — Opus 5.5.** Gets every timer and routine check, briefs developers and judges, corrects the
  Check and Evidence columns, merges by the branch table, and asks the project owner the questions that need explicit
  approval in the designated coordination chat, one at a time with options.
- **Lead — Fable 5.2.** No timers, no periodic checks. Duty wakes it for three things only: the plan of a
  big task, a rethink, a dispute with the judge. Duty sends a short complete brief: goal, what was tried,
  the judge's evidence, the open question.

## Advisor: how the orchestrator and the advisor argue

The advisor is another model family: `agy --model gemini-4-carbon-high --effort high --sandbox -p "<prompt>"`, one
question — one answer. It is called by **Lead**, in three cases: **any plan, set of options or criteria
column before it goes to the project owner for approval, whatever the size of the task** ("big" is not a condition;
added 2026-12-12 after criteria of a small task reached the project owner without the advisor), a rethink, and a
rejected judge finding that Lead is not sure about. A task without a Lead: the session that wrote the
plan or the criteria calls the advisor itself, by the same rules.

1. **Round 1.** Lead sends the plan (or the options) with the facts the advisor cannot see: numbers,
   constraints, the project owner's standing decisions. It asks for **every serious** weak point (one that can break the result, lose data, cost
   money or days of rework), most important first, with no limit on their number, and separately for
   at most 5 minor remarks. Only the serious ones are argued in round 2; minor ones Lead takes or drops.
2. **Lead answers every point**: *accept* — and changes the plan; or *reject* — with a reason that is a
   checked fact (a file, a command output, a number), not an opinion. A factual claim of the advisor is
   verified before it is accepted: the advisor does not see the repo.
3. **Round 2.** Lead sends only the rejected points with its reasons. The advisor either concedes or
   brings a **new** argument. Repeating the old one counts as conceding.
4. **Stop after round 2.** Nobody gives in just to end the argument: a point with no new argument from
   either side stays "not agreed".
5. **What the project owner sees.** Agreed points are applied without asking; the report lists them in one line
   each ("the advisor noticed → what we changed"). **Only the points not agreed go to the project owner**, one
   question each: both positions in one or two plain sentences, options with consequences, Lead's
   recommendation.
6. **Not theirs to settle.** If a point would change something the project owner decided, or touches money,
   prod, deleting data or the meaning of a criterion, it goes to the project owner even when Lead and the advisor
   agree.
7. The exchange is saved in `01-research/advisor-<topic>-r<N>.md`. Prompts to the advisor carry no keys,
   tokens or client personal data: it is an outside service.
8. **The advisor line.** Every "for approval" message to the coordinator or to the project owner carries the line
   `Советник: r1/r2 — <files>, принято N, не согласовано M`. For a single round, state r1 and the reason round 2 was unnecessary. A message without evidence goes back to the author.
9. **Coordinator gate.** Before bringing a plan, criteria or options to the project owner, the coordinator checks
   that `01-research/advisor-*-r*.md` exists in the task folder. If it does not, the coordinator sends
   the work back to the session and does not ask the project owner.
10. **Launch template.** Every new task prompt names the advisor step and its files
   (`01-research/advisor-<topic>-r1.md`, `-r2.md`) explicitly.

## Output Format

End by reporting:

- orchestration folder path
- key decisions recorded
- open human questions, if any
- research files created
- recommended next command: `/plan`
