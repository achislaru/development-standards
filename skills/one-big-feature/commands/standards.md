# Development Standards 2.0

Use this procedure through the current task record. Link existing artifacts instead of copying reports between chats. For work already in progress, begin at the next checkpoint. Do not reopen completed work for bookkeeping.

## Authority and approval

The designated project bot or owner-appointed coordinator alone assigns cross-session work and manages integration. A technical lead investigates trade-offs and judge disputes. The portfolio coordinator arbitrates shared resources through project leads. Escalate to the owner if a lead is unavailable for two checks or a critical deadline is at risk. A backup coordinator starts assigning only after an explicit transfer.

Check the current project, exact target branch, action, decision source, scope, expiry and required checks. A standing owner authorization covers only the listed action if permitted by the active environment and governing instructions. Record its source in the packet. For missing, ambiguous or conflicting authority, pause the disputed action and ask the owner once. Merge, deployment, activation, data deletion, expenditure and external communication each need their own authority. Do not infer permission from a role or a PASS.

## Before implementation and first review

For every relevant risk, add a concrete adverse example to the existing acceptance table. Use isolated synthetic fixtures. Specify the initial state, action, required result, forbidden side effect, smallest check and evidence. Look for an existing test first. Check migrations from the previous schema under the real application role, identity and access boundaries, retries, concurrency and side effects where applicable. Extend coverage for any confirmed gap. Preserve all required checks and independent review. Developers may clarify tests within approved criteria. Changing criterion meaning returns to the owner.

## Review, evidence and release

Track distinct counters per shard. A review record references the head SHA and base, judge attempts have their own round and verdict, CI has run IDs and attempts, environment failures and waits have their own causes. Track the judge limit on the same shard across author commits. A new SHA never resets the count. Identify a base-only replay separately and verify it against both parents. It still requires an updated verdict. Follow the existing project rule for counting it and escalate ambiguous exceptions before integration. On the second confirmed occurrence of the same root cause in a task, the technical lead records the violated invariant, reproduction, repair and neighbouring checks. Distinguish a new defect, regression, pre-existing problem, change in scope and unconfirmed finding. A severity label alone is insufficient. Require evidence to close or refute findings affecting data, access or security.

The judge alone classifies CHECK_ERROR with evidence. After two consecutive environment errors, repair the environment before the next attempt. On exhausting the judge limit, stop integration and follow the rethink and escalation rules. Keep the original verdict and link any authorized disposition. Do not silently turn FINDINGS into PASS. Each required PASS applies to a specific head, base, scope and evidence. After a change, obtain a fresh verdict for the final version under project policy. A delta review must explain the unchanged coverage it inherits and recheck affected seams. Changes to shared schemas, access boundaries or migrations require fresh integrated checks for the affected paths. No CI, reviewer or judge threshold is reduced.

Use one record. Mark irrelevant steps N/A with a reason and link to release evidence for intermediate PRs. Record separately: implemented, independently verified, merge-authorized, deployable, activation-authorized, observed in production. For any blocked feature behind a flag, prove the disabled path on the actual release candidate, shared schema compatibility and rollback, and record affected owners and remaining activation blockers. If isolation is uncertain, block the affected release. Capture confirmed production defects as anonymized regression scenarios. Never publish private incidents or customer data.

## Measurement

Record task acceptance time, spec ready, first PR, checks and waits, verified integration, actual release and activation. Mark forecasts separately from commitments. Test the timing of early checks only in a designated pilot. Outside the pilot preserve the normal sequence. Never infer runner savings from cancelled runs, compare different projects as equivalent cohorts or reuse an old PASS based on SHA alone.
