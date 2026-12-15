---
name: deslop
description: Remove AI-generated code slop from the branch diff and clean up code style. Run once on the branch before opening an MR or PR. Use when the user asks to deslop a branch.
metadata:
  upstream: https://github.com/cursor/plugins/tree/ccb5507cec1546dc88135c1139c811e6c59115ba/cursor-team-kit/skills/deslop
---

# Remove AI code slop

Check the diff against the base branch and remove AI-generated slop introduced in the branch.

## Focus Areas

- Extra comments that are unnecessary or inconsistent with local style
- Defensive checks or try/catch blocks that are abnormal for trusted code paths
- Casts to `any` used only to bypass type issues
- Deeply nested code that should be simplified with early returns
- Other patterns inconsistent with the file and surrounding codebase

## Guardrails

- Keep behavior unchanged unless fixing a clear bug.
- Prefer minimal, focused edits over broad rewrites.
- Keep the final summary concise (1-3 sentences).

## Final step: Comment Sicko

When the diff adds comment lines, hand them to Comment Sicko, a fresh reviewer that did not write them, then act on its accepted findings. Defer to Comment Sicko's fresh perspective.

The scope is the caller's files or diff, otherwise the same branch diff against the base branch, including the working tree.

1. Spawn a general subagent with your harness's subagent tool: `Agent` in Claude Code (`subagent_type: general-purpose`), `swarm` `spawn` in jcode, `task` in OpenCode (`subagent_type: general`), `spawn_agent` in Codex. Its prompt is [`references/comment-sicko.md`](references/comment-sicko.md) verbatim, then the scope. Do not restate its rules. If your harness has no subagent tool, run that prompt yourself in a fresh pass over the scope.
2. Inspect its report and diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty. Reshape flags on our-code surprises stay actionable. Do not restore those comments. A keep survives only with proof it is about something we cannot change. Audit missed scoped lint and TypeScript suppressions. Correctness or safety suppressions stay actionable `MUST KILL`s. Restore deletions only with exact exceptions and scoped proof. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, read the symbol's callers and `git log -L` on it. If a kill is ambiguous, do not restore. If a keep is refuted or still ambiguous, delete it. Revert and rerun one rejected report with the failure named. Reject a second, report it open, and fail `/deslop`.
3. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API.
4. Implement the smallest root-cause fix in scope. Remove every named workaround. When a fix needs a reshape beyond the scope, land the smallest in-scope fix and file a ticket for the reshape. Never bolt on symptom guards.
5. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. Offer the cheapest in-scope type, runtime, test, or CI lint. Wait for interactive approval. Unattended, encode only what the caller pre-approved. If approved, encode then delete. Otherwise delete, report the constraint open, and file a ticket for the out-of-scope work.
6. Report the deletion count, restored comments, reruns, fixes, encoding offers, encodings, unenforced constraints, and other open work with its ticket keys.
