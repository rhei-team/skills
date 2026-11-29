---
name: rhei
description: Local AST + call graph, caller blast radius, 40-day pitfall cautions, and pre-merge truth gates. Activate when exploring unfamiliar code, tracing cross-file logic, refactoring shared APIs, recalling/recording pitfalls, or running pre-merge checks; skip when the user already named the exact file to read/edit, on tiny 1-file mechanical tasks, or on general/planning chat.
---

# Rhei — Local Codebase Intelligence

Rhei maintains a live local AST + call graph, 40-day repo memory, and truth gates—100% on-device (0 bytes cloud). Under Rhei's clean split, **you pull context on demand** via `rhei_orient` (zero prompt-hook spam), while `PreToolUse` hooks silently whisper exact file cautions and sibling worktree conflicts right before you edit.

## 1. When to Use vs. Skip (Agent Decides)

- **Use `rhei_orient(goal)` first** when exploring an unfamiliar area, locating where logic lives across files, or diagnosing cross-file bugs. Rhei's repo-size + margin smart router (`1,200t–3,000t`) packs bounded AST slices, archetype delta context, callers, flow spines, reuse hints, playbooks, cautions, and layer rules in one call—faster than 5–15 chained `Glob`/`Grep` calls.
- **Skip `rhei_orient`** when the user already named the exact file to read/edit, on tiny 1-file mechanical changes, or on general/planning chat. Keep `Grep` for exact literal strings, error codes, or regex matches.
- **Never pass empty `{}`** to `rhei_orient`—always provide a concrete `goal`. If MCP tools are deferred, load `"rhei_orient"` via `ToolSearch` before falling back to `Grep`. If `rhei` MCP is not loaded (or `rhei` is missing from a stripped sandbox `PATH`), run `"$HOME/.local/bin/rhei" --repo <path> --format agent onboard|orient|impact|gate` directly. Sub-agents: pass `onboard: true`.

## 2. Tool Map (Pick the Narrowest Call)

| Need | MCP Tool / CLI | Avoid |
| --- | --- | --- |
| Map files, AST slices, cautions & layer rules | `rhei_orient(goal)` | 5–15 chained `Glob`/`Grep` calls |
| Walk exact connected neighborhood around seeds | `rhei_expand(seeds)` | Reading whole modules blindly |
| Check callers, blast radius & covering tests | `rhei_impact(targets)` / `rhei_graph` | Manual regex caller hunting |
| Search indexed code, symbols, docs, memories | `rhei_search(query, mode)` | Blind full-tree scans |
| Recall anchored pitfalls, decisions & invariants | `rhei_memory_recall(query\|target)` | Guessing undocumented rules |
| Record a caution, decision, or review comment | `rhei_record(action="memory_add", ...)` | Leaving traps undocumented |
| Inspect status, delta, work, dream, health, gates | `rhei_review(view=...)` | Scraping git/logs manually |
| Cross-repo activity, attention & connected apps | `rhei now` / `rhei_review(view="now"\|"connected")` | Checking repos & logs one by one |
| Exact literal string, error code, or regex | `Grep` | — |

## 3. Impact & Graph Before Refactoring

- Run **`rhei_impact(targets, depth=2)`** before changing any shared signature, export, or core helper to surface reverse dependents, exact covering tests (top-8 + omitted group counts), and blind spots in the same pass.
- Use **`rhei_graph(op, target)`** for targeted `callers`, `callees`, `symbols`, `map`, or `services` lookups, and **`rhei_expand(seeds)`** for exact neighborhood traversal.

## 4. Memory & Institutional Rules

- **Recall before editing risky code:** `rhei_memory_recall(target="path#symbol")` or `rhei_memory_recall(query="...")`. Cautions always surface.
- **Record durable lessons** when fixing a non-obvious trap or invariant:
  `rhei_record(action="memory_add", kind="caution", anchor="path#symbol", body="...")` (also `kind="decision"|"candidate"`, `fallback_to_file=true`, `review_comment`, `insight_verdict`).
- **Keep anchors fresh:** run `rhei mem check` to spot drifted/orphaned cautions and `rhei mem reanchor --all` after refactors.

## 5. Delta, Parallel Worktrees & Handoffs

- **Respect `PreToolUse` `!` whispers:** cautions and sibling-worktree conflict alerts are anchored to real past failures, invariants, or active leases.
- **Coordinate parallel worktrees:** `rhei work` / `rhei work tree` / `rhei work handoff` (or `rhei_review(view="work"|"delta"|"handoff")`) for leases and compaction continuity.
- **Audit 40-day session hotspots:** `rhei delta audit --since 40d` surfaces thrash files and cross-model friction without reading raw chats.

## 6. Truth Gate & Verification

- **Before merge or handoff**, run `rhei_review(view="gate_check")` (`rhei gate check`) for invariants, architecture walls, and sibling conflicts.
- **Full verified finish:** `rhei_review(view="finish", verify_cmd=["..."])` runs verification + delta + conflict + architecture-wall gates + status in one pass.

## 7. Dream & Local Intelligence

- **Local Dream sweeps** mine co-change clusters, recurring traps, execution flow spines, reuse hints, playbooks, and repo health—100% on-device:
  - `rhei dream brief` / `rhei_review(view="dream_brief")` — view current brief, flow spines, reuse hints, and playbooks.
  - `rhei dream run` — trigger a local Dream pass; `rhei_review(view="health", sweep=...)` for targeted sweeps (`flows`, `duplicates`, `decay`, `drift`, `risk`, `test-intel`, `dormant`, `complexity`, `architecture`, `dead-code`).
- **Provider pause notices:** if you see a one-shot `[rhei] Dream provider paused` notice, mention it once to the user and offer to run `rhei provider`.

## Setup (Agent-Driven Onboarding)

If `rhei` is missing, install via the user's preferred method (`brew install rhei-team/tap/rhei` or `curl -fsSL https://rhei.team/install.sh | sh`) and run:

```bash
rhei setup --non-interactive
```

Then ask the human: *"How should Rhei learn? (Local intelligence `$0` on-device / Local + subscriptions / OpenRouter-BYOK / Awake only)"* and save their choice with `rhei provider set --mode <local|hybrid|byok|awake_only> --daily-cap <N>`. `rhei setup` wires detected hosts (MCP, hooks, and this skill), starts `rheid`, indexes the repo, and builds your local Dream Pulse (secret-scrubbed, zero raw chats stored).
