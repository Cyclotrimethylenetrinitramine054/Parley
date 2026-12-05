# Parley — Auto review dialog

Parley adds three model-facing behaviours on top of the shipped Auto review permission preset. It does not replace that preset, does not weaken it, and does not modify the installed Harness.

## What the model gains

1. **A status line.** While the session's permission preset is `auto`, the runtime context states that Auto review is active and that every tool call is judged by a separate reviewer before it runs. Without it, the model sees only the sandbox and approval projections, which for Auto read as "full access" and "approval prompts enabled".
2. **The denial reason.** When a call is finally denied (`AUTO_REVIEW_DENIED`) or refused after the approval prompt (`APPROVAL_REJECTED` with a reviewer-authored prompt), the reviewer's own reason is appended to the model-facing tool result. When the reviewer gave no reason, the result says so and points at the appeal tool.
3. **A bounded appeal.** `auto_review_dialog` asks the same reviewer one concrete follow-up about a denial: what drove it, and which specific change would make such an action acceptable. The answer ends in `DECISION: ALLOWABLE` or `DECISION: STILL_DENIED`. At most 3 rounds are kept per denied call, with the earlier exchange carried forward.

## What it deliberately does not do

- It never grants, widens, or replays permission. An appeal that ends in `ALLOWABLE` is advice about a future call; the model must re-issue the call, which is reviewed again from scratch.
- It does not intercept or rewrite the review decision itself. The denial you see is the reviewer's own decision; only the model-facing text of that denial is enriched.
- It does not run without Auto review. The tool is advertised only while the session preset is `auto`, and the status line and reason projection are inert in every other preset.
- It does not add a second reviewer call per denial. Only an explicit `auto_review_dialog` call spends an extra reviewer request.

## Where the reason comes from

| Path | Source |
|---|---|
| Final denial | `tool/result.error.info.reason`, written by the Auto review plugin |
| Refused after approval | the `approval/asked` audit event for that call id, whose `reason` starts with the reviewer's prompt |

Both are read in `tools/post-execute`, so the behaviour is independent of middleware ordering.

## Requirements

The `@deepseek-ai/dsh-experimental-auto-review` bundle must be installed in the profile and the session must use the Auto review preset.
