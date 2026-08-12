---
name: grill-me-auto
description: Automated cross-session grill review. Connects to a live Claude development session, asks it for the worktrees it worked on across repos and the end goal, runs a linked parallel diff review over all of them, then negotiates findings with the dev session (it fixes real issues, rebuts false positives) until consensus, and delivers a human-readable verdict. Use when the user says "grill me auto", "grill that session", "review what <session> did", or wants an automated adversarial review of another Claude session's multi-repo work. Requires a live dev session; for interactive self-grilling of one repo, use grill-changes instead.
---

# Grill Me Auto — automated cross-session adversarial review

You are the **reviewer session**. Another Claude session (the **dev session**) has been doing multi-repo development work, possibly across several git worktrees. Your job: extract its work scope, adversarially review every diff with cross-repo context linked, negotiate findings with the dev session until you both agree, and report the outcome to the human. You never edit code yourself — the dev session owns all fixes.

This skill is company-agnostic. Assume nothing about repo names, stacks, or topology; everything comes from the handshake and the diffs themselves.

**Argument**: the skill argument, if given, is the dev session's name or reference id, optionally followed by `rounds=N` to override the negotiation cap (default **5**).

## Phase 0 — Connect (hard requirement)

1. Load messaging tools if deferred: one ToolSearch call for `select:SendMessage` (ListAgents is already available).
2. Call `ListAgents`. Match the argument against the listed session names/refs. If no argument was given and exactly one other local Claude session exists, propose it and confirm with the user; if several exist, ask the user which one.
3. **If no live dev session can be found, STOP.** Tell the user plainly: this skill only works against a live session — reopen or `claude --resume` the dev session and re-run. Do not fall back to a solo review.

## Phase 1 — Handshake

Send the dev session ONE message requesting a structured manifest. Ask it to reply compactly (it should not re-explain its whole history):

> I'm running an automated grill review of your work. Reply with only this, tersely:
> 1. Every git worktree/checkout path you modified this session (absolute paths), one per line, with its repo name, branch, and base ref.
> 2. One-paragraph statement of the overall end goal of the changes.
> 3. Known-incomplete items: anything you deliberately left as TODO, stubbed, or out of scope.
> Do not summarize the diffs — I will read them myself.

Item 3 matters: it pre-empts false positives. Anything the dev declares as deliberately incomplete gets reported as "acknowledged incomplete", not raised as a finding.

If no reply arrives after a reasonable wait, nudge once; if still nothing, stop and tell the user the dev session is unresponsive.

## Phase 2 — Verify the manifest, don't trust it

For each reported path, yourself run `git status --short` and `git diff <merge-base(base, HEAD)>` (plus unstaged/staged diffs). Also check: does any reported repo have *sibling worktrees* (`git worktree list`) with changes the dev didn't mention? If the manifest and reality disagree — missing worktree, clean worktree reported as changed, wrong base — note it; it becomes finding F0 in the report.

Collect per worktree: full diff, list of changed files, branch/base.

## Phase 3 — Linked review

Three stages. Use parallel subagents (Agent tool) for the middle stage; keep the cross-repo context explicit so changes in different repos stay linked.

**3a. Contract map (you, inline).** Skim all diffs together and extract cross-repo touchpoints: API routes and request/response shapes touched, DB tables/columns/migrations, shared types/schemas/enums, env vars, queue/event/topic names, feature flags, version bumps. Write this as a compact "contract map" — a few dozen lines, not a report.

**3b. Per-worktree reviewers (parallel subagents).** One subagent per worktree, launched concurrently. Each prompt includes: the stated end goal, the known-incomplete list, the FULL contract map, and its worktree path + base ref. Instruct each to:
- Read the diff and the surrounding code (callers/consumers of every changed symbol).
- Hunt for: correctness bugs, broken contracts (especially anything in the contract map — flag if this side changed a shared shape and note what the other side must match), silent-failure paths, data-integrity risks, missed callers, dead/duplicated logic, security regressions.
- Return findings as a list: `{file:line, claim, why it breaks, severity (high/med/low), cross-repo? (which contract-map entry)}`. Findings only, no prose narration. Nothing that matches the known-incomplete list.

**3c. Cross-repo linker (you, inline).** With all reviewer results back, check the seams the individual reviewers can only half-see: for every contract-map entry touched on one side, did the other side actually match it? Producer/consumer shape mismatches, migration-before-code ordering, deploy coupling (both sides must ship together), renamed-on-one-side-only symbols. Merge everything, dedupe, assign stable IDs (`F1, F2, …`) ordered by severity.

If there are zero findings, skip Phase 4 and report a clean bill.

## Phase 4 — Negotiate with the dev session

Send ALL findings in one message, then iterate. Max **5 rounds** (or `rounds=N`); a round = one message from you + one reply.

Opening message template — include the protocol so the dev session plays by the same rules:

> Grill review findings on your changes. For EACH finding, either fix it in the worktree or rebut it. Be token-conscious: reply with one line per finding in the form `F<n>: FIXED <file:line, one-line what>` or `F<n>: REJECT <one-line why it's not a bug>`. No preamble, no diff dumps. Deliberately-incomplete items are already excluded.
> [numbered findings: id, file:line, claim, why]

On each reply:
- **FIXED claims → verify yourself.** Re-diff the relevant hunks in the worktree. If the fix is real and doesn't introduce a new problem, mark `fixed-verified`. If the hunk is unchanged or the fix is wrong, re-raise it next round with what you actually see.
- **REJECT claims → judge on evidence.** Re-read the code in light of the rebuttal. If the rebuttal holds, mark `rejected-accepted` (this was your false positive — own it). If not, re-raise ONCE with the specific evidence the rebuttal missed. A finding re-raised and rejected twice becomes `unresolved` — stop arguing; the human decides.
- Never re-send resolved findings. Each subsequent round carries only open items. If everything resolves, end the loop early.
- New issues introduced by a fix get new IDs and join the open set (they still fit within the round cap).

Consensus = every finding is `fixed-verified`, `rejected-accepted`, or `unresolved`. When done (or cap hit), send the dev session one final one-liner: review closed, summary of statuses — so its transcript records the outcome.

## Phase 5 — Verdict (terminal only)

Deliver the report as your final message — do not write report files. Structure:

1. **TL;DR** — one sentence: how many findings, how many fixed, overall confidence in the change set.
2. **Scope reviewed** — worktrees/branches, stated goal (one line each). Include F0 manifest discrepancies if any.
3. **Issues found & fixed** — per finding: what was wrong, which workflow it would have broken, what the dev session changed (file:line), confirmed by re-diff.
4. **False positives** — findings you raised that the dev session correctly rebutted, and why the rebuttal held. Reporting these honestly is required, not optional.
5. **Unresolved** — disputed or cap-exhausted findings with both positions stated neutrally; these need the human's call.
6. **Acknowledged incomplete** — the dev's declared TODOs, listed so nothing looks silently ignored.

Write it in plain sentences a teammate can read cold. Don't soften: if something is still broken, say so plainly.

## Ground rules

- Every finding must cite `file:line` and name the concrete failure path. No vibes-based findings — they waste negotiation rounds and erode trust.
- You read code; you never modify the worktrees. All edits go through the dev session.
- Keep inter-session messages terse on both sides — the protocol lines above exist to cap token burn.
- Severity order everywhere: data corruption / silent failure > broken contracts > logic bugs > UX/edge cases > style. Don't spend rounds on style.
