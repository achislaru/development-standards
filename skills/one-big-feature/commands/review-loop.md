# /review-loop

Use after `/implement`.

Input:

- integrated feature branch or PR
- `03-specs/`
- `04-implementation/`
- current test results

Output:

- review reports in `05-reviews/`
- fixes applied through writer/fix agents
- `final-approval-packet.md`

## Procedure

1. Confirm the integrated branch or PR is ready for review.
2. Deploy reviewer agents by risk area or implemented PR/spec.
3. Every reviewer must review the full integrated feature, not only an isolated shard.
4. Require reviewers to inspect adjacent contracted specs.
5. Collect scores and findings.
6. If any review is below pass threshold, send findings to writer/fix agents.
7. Re-run affected tests and integration checks.
8. Re-review until all review scores pass or the human accepts residual risk.
9. Write `final-approval-packet.md` using `templates/final-approval-packet.md`.
10. Check authority for each action under `commands/standards.md`. Ask for outstanding approvals.

## Reviewer Prompt

```text
You are a reviewer for a One Big Feature integrated PR.

Review the full integrated feature, not only one shard.

Read:
- 00-discovery.md
- 02-master-plan.md
- all files in 03-specs/
- all handoffs in 04-implementation/
- the integrated diff or PR

Focus on:
- correctness
- adjacent-spec contract compatibility
- missing tests
- broken user flows
- security/privacy risks
- migrations and rollback
- performance
- maintainability
- scope drift
- docs and rollout gaps

Return a review report with:
- score from 1 to 5
- pass/fail recommendation
- actionable findings with file references
- reproduction steps where relevant
- required validation
- adjacent-spec synthesis notes

A 5 means you would approve the PR after the listed validation.
```

## Rating Standard

| Score | Meaning |
| --- | --- |
| 5 | Ready for human approval after listed validation |
| 4 | Mostly ready, small issues or test gaps |
| 3 | Significant issues remain |
| 2 | Major correctness or integration risk |
| 1 | Not coherent or not reviewable |

## Judge with checks

"Duty" = the designated project coordinator (Opus). "Lead" = the technical lead (Fable). See commands/orchestrate.md.

### Order — nothing reaches a ready PR before PASS

1. The **developer** runs every line of the spec's Acceptance checks itself and puts the output in the
   handoff. Duty returns a handoff without that output at once, without calling the judge.
2. Duty merges fresh base into the branch and runs the targeted tests and the build on that fresh merge.
3. The **judge on Codex** repeats the checks independently and brings evidence.
4. Only after `PASS` the PR is opened as ready (or its Draft mark is removed).

### Two levels of judging

| Level | When | How |
|---|---|---|
| Light | one PR, no UI, no money, security, migrations or API contracts | commands and targeted tests only; no network, no Docker |
| Full | a big task, UI, the critical paths listed in the project's CLAUDE.md, any round after a failed one, an acceptance check that needs containers, the real app or the network | the same, plus the real app or CLI; network and Docker on |

The reference judge is GPT-6.3-Astra at medium effort for both levels. Use the approved project configuration.

Docs-only and text-only edits are not feature work and get no judge. A shard that is not a finished
screen or scenario is judged without starting the app; the integrated feature repeats every
**user-facing** criterion and the seams between shards, not the shards' internal criteria.

### How the judge runs

The example below requires project-specific helpers and permissions. Follow the project’s approved setup for worktrees, heavy tests, networking and containers.

    scripts/judge-worktree.sh <head-sha> <slug> <round>      # per project: detached copy + deps/env links
    heavy-run -- codex exec -m gpt-6.3-astra -c model_reasoning_effort=medium -s workspace-write <network> \
      -C <judge-dir> --skip-git-repo-check "<judge prompt>" \
      > .agent/one-big-feature/<slug>/05-reviews/<shard>-judge-round-<N>.md

- `<network>` is empty on Light and `-c sandbox_workspace_write.network_access=true` on Full (see
  "Network and Docker" below).
- `heavy-run --` wraps the call only when the checks include a heavy run.
- The judge writes evidence to `<judge-dir>/evidence/`; Duty copies it to
  `.agent/one-big-feature/<slug>/05-reviews/evidence/` and only then removes the copy.
- **Until a project has `scripts/judge-worktree.sh`**, its judge works in Light mode only (commands and
  tests), and real-app evidence comes from the developer. The script is the project's first task.
- Nothing from the judge copy is committed or pushed. The judge never writes the fix.
- **Search .** Every judge and reviewer prompt carries this line: "Search the
  files of this copy with `rg`. Do not run `git grep <pattern> HEAD` or any other revision: the copy is
  already on the right commit. If you do use `git grep`, add `-I`." Developers and orchestrators follow the
  same rule. Reason: `git grep` with a pattern takes about 15 bytes of memory for every byte of each image
  or PDF it passes — 7 GB for one whole-repository search in a media-heavy project, against 0.01 GB for `rg` (measured
  2026-12-15); the queue does not see such a spike.

### Network and Docker

With plain `-s workspace-write` the judge reaches neither the internet, nor GitHub, nor the Docker socket.

- **Light: no network.** Before the launch Duty puts a snapshot into `<judge-dir>/inputs/`: the
  `gh pr checks` output, the CI logs those checks refer to, measurements — each with the head SHA it was
  taken at. The judge reads the snapshot and does not call GitHub.
- **Full: network and Docker on**, so the judge starts the app and its containers itself. Its prompt then
  carries these five rules:
  1. Outside this copy you only read: no `git push`, no comments, reviews, labels, status changes or any
     other write to GitHub, git remotes or external APIs.
  2. Start containers only under your own project name (`COMPOSE_PROJECT_NAME=judge-<slug>-r<N>`) and on
     free ports you pick yourself; never use, stop, restart or remove containers, images, networks or
     volumes you did not start.
  3. Mount only paths inside this copy and `/tmp`; test only the services you started yourself, never a
     port that was already taken.
  4. Before you finish, with any verdict, stop and remove everything you started
     (`docker compose down -v` under your project name).
  5. Do not repair the host. A check you could not run because of the environment (no network, a taken
     port, Docker not answering, a rate limit) is `CHECK_ERROR` for that line with the exact reason and
     the commit SHA, never a finding against the code.
- After the judge exits, Duty removes whatever is left under that project name: a timeout or a crash
  skips rule 4.
- Rule 5 holds on both levels. A Light check that turns out to need containers or the network is
  `CHECK_ERROR`, and Duty re-runs that judge on Full.

### Verdict — three outcomes

- `PASS`: every acceptance line passed with evidence, no blocking finding. Minor notes (naming, style,
  docs) may be attached to a PASS; they do not cost a round.
- `FINDINGS`: blocking findings only (an acceptance line fails, a bug, data loss, security or privacy
  risk, a broken contract), each with evidence and file:line.
- `CHECK_ERROR`: the check or the environment failed, not the code. It does not raise the developer
  step and does not count as a round; Duty fixes the command or the environment and re-runs. Two
  `CHECK_ERROR` in a row: stop and repair the environment first.
- Only **Lead** may reject a judge's finding as false, with the reason written into the review file.
- Codex unavailable: the same prompt on a Fable agent with no author context, report marked `-fable`.
  The Codex judge is re-run before release only for changes touching money, security, migrations or prod.

### Developer ladder

| Step | Developer | Goes up when |
|---|---|---|
| 1 | Opus 5.5, medium effort | a blocking finding is still open after one fix attempt on this step |
| 2 | Opus 5.5, high effort (same session) | the same |
| 3 | Fable 5.2, a fresh session with a short handoff: spec, diff, open findings | — |

- **Round limit: 5 judge rounds per shard.** Duty may add one more round once, and only if the findings
  got fewer, no old finding came back, and one local fix is left.
- **Rethink** — when the same root cause failed twice on Fable, or the round limit is reached. Duty wakes
  Lead. Lead may change the approach **itself, once per task**, only if none of these change: the
  criteria, the scope, the contracts between shards, the data schema, the architecture or dependencies.
  The advisor confirms that the boundary holds. The dead end and the decision go into the project owner's morning
  list. A second rethink, or a change in any of the five, goes to the project owner as options.
- Count steps and rounds per shard in `progress.md`.

## Escalation and final evidence

On the second confirmed occurrence of one root cause, pause the repeated patch pattern and involve the technical lead. Keep reviewer versions, judge rounds and CI attempts separate. The judge limit is a stop for integration and a rethink, never an automatic PASS. After two consecutive CHECK_ERROR verdicts fix the environment. Record findings, fact checks and authorized exceptions separately. Require a fresh verdict tied to the exact final head, base and coverage. See `commands/standards.md`.

## Loop Rule

The loop continues until:

- every reviewer returns 5 and the judge returns `PASS`, or
- the human explicitly accepts documented residual risk.

Silence is not approval.
