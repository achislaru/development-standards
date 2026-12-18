---
name: cto-council
description: Convene two independent High-effort advisers for CTO architecture choices, cross-project standards, systemic quality risks or an explicit request for the CTO council. Use the model evaluation procedure when maintaining this council.
---

# CTO Office council

The CTO owns the conclusion. The council provides independent evidence and counterarguments. It has no authority to deploy, merge, spend money, alter project settings, dispatch work or replace the acceptance judge.

## Convene

1. Read the active pair from `models.json` beside this file. Pin both IDs and High for this decision, including round two. If a pilot relies on the council, record the pair in its protocol and use it through the cohort. An explicit request for a specific model takes precedence for that consultation.
2. Prepare a short, sanitised brief containing facts, limits of the evidence, constraints, options, proposed recommendation and the question. Exclude private names, identifiers, credentials, customer data, repository contents and raw traces. Use a clean temporary directory without project files. Check that both CLI providers are available and respect their configured access controls.
3. Run two independent one-shot agents concurrently. Give each its own role from `roles/claude.md` or `roles/gemini.md` and the same brief. Do not show either one its peer's answer in round one. Send plain prompt text as a single argument using safe quoting or a subprocess argument list. No shell evaluation of model output.
   - Claude Code: `claude -p --model '<claude.id>' --effort 'high' --tools '' --no-session-persistence --output-format 'json' '<role and brief>'`.
   - Antigravity: `agy --model '<gemini.id>' --effort 'high' --sandbox --print-timeout '480s' --output-format 'json' -p '<role and brief>'`.
4. Require a substantive answer and successful provider status. Verify the model identity in metadata when available. Report the difference between requested and observed identity. A missing answer, fallback to another model or quota error is a partial review. Retry transient failures once. Keep unresolved decisions open when a required review is unavailable.
5. Verify claims with actual evidence. For each serious point record the recommendation, evidence, decision and change. Return only disputed substantive points to that adviser for one last round. Record remaining disagreements and take decisions reserved to the owner to them.
6. Save `01-research/advisor-<topic>-claude-r1.md` and `advisor-<topic>-gemini-r1.md` with actual model ID, effort, input, answer and disposition. Add r2 only when used. Report accepted and unresolved counts, evidence links, next action and limitations. Keep private records outside public repositories.

Use this council for CTO-level decisions. Regular project reviews follow their own advisor and judge rules. For model maintenance read [selection.md](selection.md) and [benchmark.md](benchmark.md).
