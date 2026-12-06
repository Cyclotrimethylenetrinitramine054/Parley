# Parley

**Model-visible Auto review for DeepSeek Harness.**

A parley is a negotiation across a line: both sides get to speak. Here the model gets to see that it is under review, and to ask the reviewer why.

Parley is an additive layer for the shipped Auto review permission preset of [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`@deepseek-ai/dsh-experimental-auto-review`). It does not replace that plugin, does not change its review logic, and does not modify the installed Harness. It only makes the existing review legible to the model and gives the model a way to ask about a decision.

The npm package name and the Cordis row stay `dsh-auto-review-dialog`; **Parley** is the project name.

[中文](README.zh.md)

## The problem

Under the official Auto review preset:

- the model sees only two permission projections — the sandbox policy (`danger-full-access`) and the approval policy (`ask`) — and has no idea a per-call LLM reviewer exists;
- a denial reaches the model as a fixed sentence, while the reviewer's own reason is stored as user-facing structured detail and explicitly never enters model content;
- the reviewer takes exactly one turn and returns strict JSON. The model cannot ask why, or whether a narrower action would be acceptable.

## What this adds

| Capability | Mechanism |
|---|---|
| The model knows Auto review is active | A `systemPrompt.context()` line, order 116, emitted only while the session preset is `auto` |
| The reviewer's reason reaches the model | `tools/post-execute` appends the reason to the failed call's model-facing result |
| The model can ask the reviewer one bounded question | The `auto_review_dialog` tool (max 3 rounds per denied call) |

## What actually happens once it is installed

**Parley adds no review step and removes no prompt.** Under the default `ask` policy a reviewer denial still opens the approval prompt, exactly as it did before. The reason reaches the model only when that prompt ends in a refusal.

One denied call, step by step:

| Step | Without Parley | With Parley |
|---|---|---|
| 1. The model calls a tool | dispatched | unchanged |
| 2. The reviewer judges it | `allow` → runs; `deny` → approval prompt | unchanged |
| 3. The prompt appears | you approve or refuse | **unchanged: same prompt, same buttons** |
| 4a. You **approve** | the call runs; the model sees a normal result | unchanged — the model still sees a normal result and never learns the reviewer objected |
| 4b. You **refuse** | the model sees `the user rejected tool "x"` and nothing else | the model sees that sentence **plus the reviewer's own reason** |
| 4c. The policy is `never` (no prompt at all) | the model sees a fixed denial sentence | the model sees the fixed sentence **plus the reviewer's own reason** |
| 5. The model wants to know more | impossible | `auto_review_dialog`, up to 3 rounds; nothing executes |

Where each reason comes from:

| Situation | Source |
|---|---|
| Final denial under `never` (`AUTO_REVIEW_DENIED`) | `tool/result.error.info.reason`, written by the Auto review plugin |
| Refused after approval under `ask` (`APPROVAL_REJECTED`) | the `approval/asked` audit event for that call id, whose `reason` the reviewer authored |

Both are read in `tools/post-execute`, so nothing here depends on middleware ordering or on wrapping the shipped plugin.

### Three things to know before installing

1. **The prompt still interrupts you.** If you hoped Parley would stop Auto review from asking, it does not. Only setting the approval policy to `never` removes the prompt, and that also removes your veto.
2. **Approving hides the objection.** When you approve a denied call, the model gets an ordinary success and never learns the reviewer had objected. Parley does not attach that warning today.
3. **Reviewer failures are out of scope.** A timeout or a malformed verdict fails the call as `AUTO_REVIEW_FAILED` with a technical message; Parley leaves that path untouched.

The status line rides the runtime-context snapshot, which the Harness injects when the snapshot changes, not on every turn. It appears once the session switches to `auto`.

## What it deliberately does not do

- **Never grants anything.** An appeal ending in `DECISION: ALLOWABLE` is advice about a future call. The model must re-issue the call, which is reviewed again from scratch.
- **Never replays a denied call.** No automatic retry exists.
- **Never rewrites a review decision.** Only the model-facing text of an existing denial is enriched.
- **Never changes approval prompts.** See **What actually happens once it is installed**: the prompt still appears, and its copy is unchanged.
- **Never runs outside Auto review.** The tool is advertised only while the session preset is `auto`; the status line and reason projection are inert in every other preset.
- **Adds no reviewer call per denial.** Only an explicit `auto_review_dialog` spends an extra request.

## Install

The `@deepseek-ai/dsh-experimental-auto-review` bundle must already be installed in the profile, and the session must use the Auto review preset.

```sh
# from GitHub
dsh plugin --profile web add github:Cyclotrimethylenetrinitramine054/Parley

# or from a local checkout
dsh plugin --profile web add /absolute/path/to/dsh-auto-review-dialog
```

Or use **Plugins → Add plugin** with the package directory, then restart if the page asks for it.

## Use

1. Switch the session to Auto review (`/permission auto` or the permission picker).
2. The next runtime-context snapshot now carries an `Auto review is active for this session…` paragraph.
3. When you refuse a call the reviewer denied (or the policy is `never`), its result ends with the reviewer's own reason.
4. If the reason is unclear, call `auto_review_dialog`:

```
auto_review_dialog({
  message: "Which part of this call drove the denial, and what would need to change?",
  tool_name: "pwsh"                 // optional; defaults to the most recent denial
})
```

The answer ends in `DECISION: ALLOWABLE` or `DECISION: STILL_DENIED`.

## Cost

- The status line is part of the runtime-context snapshot, which DeepSeek Harness injects only when the snapshot changes — not on every turn.
- A denial costs nothing extra: the reason was already in the durable result detail.
- An appeal costs one reviewer request (plus the ordinary review of the appeal tool call itself).

## Verification status

- Status line: observed in a live session's runtime context.
- Appeal dialog: exercised live, including multi-round context retention and the 3-round cap.
- Denial-reason projection: covered by an offline suite against the real module with a mock Cordis context (seven checks: auto-only status, verbatim reason forwarding, no-reason fallback, approval-audit recovery, unrelated-rejection pass-through, non-auto pass-through, tool visibility gating). A live end-to-end `AUTO_REVIEW_DENIED` was not produced during development.

## Compatibility

Written against `@deepseek-ai/dsh-experimental-auto-review` 0.2.2-rc.5 and DeepSeek Harness 0.2.2-rc.5. It reads only stable surfaces: `systemPrompt.context()`, the `tools/post-execute` waterfall, `tools.register({ when })`, `permissionPresets.current()`, and the session audit events `tool/result` and `approval/asked`.

The reviewer policy text used by the appeal dialog is a verbatim copy of the shipped policy, so the appeal reasons with the same risk model. If a future Harness changes that policy, the copy should be refreshed.

## Relationship to other plugins

Several community plugins implement their own review engine (`dsh-auto-review`, `dsh-agent-approval`, `dsh-smart-approval`, and others). They replace or bypass the shipped reviewer. This plugin is the opposite shape: it assumes the official reviewer and only adds visibility and a follow-up channel on top of it.

## How this was built

Parley was built in collaboration between a human operator and an AI coding agent — DeepSeek Harness's root agent `lead`, running `deepseek-v4.1-flash`.

- **Decisions were human.** The operator chose the shape at every branch: an additive layer rather than a replacement reviewer; a runtime-context line rather than a per-denial notice; a three-round cap that carries the earlier exchange; and the rule that an appeal never retries automatically.
- **Implementation was collaborative.** The agent wrote the plugin, the offline verification suite, the documentation, and the icon, then installed the bundle into a live profile and exercised it in a real session.
- **Claims were checked, not assumed.** Every behavioural statement here was verified against the running Harness or against the installed module. The gaps are listed under **Verification status** — including the one path that was verified only offline.

The code and prose in this repository are AI-generated unless a line says otherwise. Corrections, reviews, and patches are welcome.

## License

MIT
