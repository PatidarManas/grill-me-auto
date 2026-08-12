# grill-me-auto

**Automated cross-session adversarial code review for Claude Code.**

One Claude Code session did the development work. This skill turns a *second* session into a relentless reviewer that interrogates the first one — automatically. The reviewer extracts the dev session's work scope, reviews every diff across every repo and worktree it touched (with cross-repo context linked), then negotiates findings directly with the dev session: real bugs get fixed by the dev session, false positives get rebutted, and everything ends in a human-readable verdict.

No copy-pasting diffs between terminals. No re-explaining context. The two sessions talk to each other.

## Why

Modern agentic development often spans multiple repos and git worktrees in one session — a backend change here, a frontend consumer there, a migration in a third place. Reviewing that work well requires *linked* context: a reviewer that knows the frontend changed the same endpoint's payload the backend just renamed. And the session that wrote the code is the one best positioned to fix what a reviewer finds — it still has all the context loaded.

`grill-me-auto` wires those two together:

- The **dev session** owns the code and all fixes.
- The **reviewer session** owns skepticism: it verifies rather than trusts, at every step.

## How it works

```
 you                reviewer session                    dev session
  │  /grill-me-auto      │                                  │
  ├─────────────────────>│                                  │
  │                      │  1. handshake: worktrees? goal?  │
  │                      │     known TODOs?                 │
  │                      ├─────────────────────────────────>│
  │                      │<─────────────────────────────────┤
  │                      │  2. verify manifest (git diff    │
  │                      │     every worktree itself)       │
  │                      │  3. linked review:               │
  │                      │     contract map → parallel      │
  │                      │     per-worktree reviewers →     │
  │                      │     cross-repo linker            │
  │                      │  4. findings F1..Fn ────────────>│
  │                      │<──── FIXED / REJECT per finding ─┤
  │                      │      (re-diff to verify fixes,   │
  │                      │       judge rebuttals; ≤5 rounds)│
  │  5. verdict report   │                                  │
  │<─────────────────────┤                                  │
```

1. **Connect** — the reviewer finds the dev session via `ListAgents` (Claude Code's cross-session messaging). Requires the dev session to still be alive.
2. **Handshake** — one terse structured request: worktree paths + branch/base per repo, a one-paragraph end goal, and a list of *deliberately* incomplete items (so known TODOs don't surface as false positives).
3. **Verify, don't trust** — the reviewer re-runs `git status`/`git diff` against the merge-base in every reported worktree itself, and checks for worktrees the dev session forgot to mention.
4. **Linked review** — a *contract map* is extracted from all diffs together (API shapes, DB columns, shared enums, env vars, event names…), then one parallel subagent reviews each worktree carrying the full map, then a cross-repo linker pass checks the seams: producer/consumer mismatches, migration ordering, deploy coupling.
5. **Negotiate** — all findings go to the dev session with a strict one-line-per-finding reply protocol (`F3: FIXED …` / `F3: REJECT …`) to keep token burn low. Capped at 5 rounds. `FIXED` claims are **re-diffed and verified, never trusted**. A finding rejected twice stops being argued and escalates to you.
6. **Verdict** — a plain-language report: issues found and fixed (with `file:line`), false positives honestly owned, unresolved disputes with both positions stated for the human to arbitrate, and the dev's acknowledged-incomplete list.

Every finding ends in exactly one state: `fixed-verified`, `rejected-accepted`, or `unresolved`.

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/PatidarManas/grill-me-auto.git ~/.claude/skills/grill-me-auto
```

That's it — new Claude Code sessions will pick it up automatically. (For a project-scoped install, clone into `<project>/.claude/skills/grill-me-auto` instead.)

## Usage

Keep your dev session open. In a **new terminal**, start a fresh Claude Code session and run:

```
/grill-me-auto
```

The reviewer lists live peer sessions and asks you to pick the dev session — names are auto-derived from what each session is working on (e.g. `login-with-microsoft-5a`), so the right one is usually obvious. If you already know the name:

```
/grill-me-auto login-with-microsoft-5a
```

Optionally override the negotiation cap:

```
/grill-me-auto login-with-microsoft-5a rounds=3
```

## Requirements

- Claude Code with cross-session messaging (`ListAgents` / `SendMessage`) available.
- Both sessions on the **same machine** — peer messaging is local.
- The dev session must still be running (resume it with `claude --resume` if you closed it). This skill deliberately refuses to run a degraded solo review: negotiating with the session that holds the context *is* the point.

## Design principles

- **Company-agnostic.** Nothing about your repo names, stack, or topology is assumed; everything comes from the handshake and the diffs.
- **Trust nothing, verify everything.** The manifest is re-checked with git. Fix claims are re-diffed. Rebuttals are judged against the actual code.
- **Token-conscious by protocol.** Inter-session messages follow fixed compact formats; resolved findings are never re-sent.
- **Honest about false positives.** Findings the dev session correctly rebutted are reported as such — a reviewer that hides its misses can't be calibrated.
- **Severity over style.** Data corruption and silent failures first, broken contracts next; style nits don't get negotiation rounds.

## License

MIT
