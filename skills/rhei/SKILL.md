---
name: rhei
description: Local AST + call graph, caller blast radius, 40-day pitfall cautions, and pre-merge truth gates. Activate when exploring unfamiliar code, tracing cross-file logic, refactoring shared APIs, recalling/recording pitfalls, or running pre-merge checks; skip when the user already named the exact file to read/edit, on tiny 1-file mechanical tasks, or on general/planning chat.
---

# Rhei — Local Codebase Intelligence

Rhei maintains a local code graph, code-anchored repo memory, raw session trails, and pre-merge truth gates. Pull context on demand via MCP tools; `PreToolUse` hooks whisper exact file cautions and sibling worktree conflicts before edits.

## 1. When to Use vs. Skip

- **Use `rhei_orient(goal)` first** for unfamiliar areas, cross-file tracing, or multi-file bugs. One call packs bounded `BODY [i] L<start>-<end>` slices, callers, flow spines, reuse hints, playbooks, cautions, and layer rules. When you know a symbol name, pair `rhei_orient(goal)` with `rhei_search(query, mode="symbols")` in parallel.
- **Slice-Trust:** For lines already shown in `BODY [i] L<start>-<end>`, re-read only if elided (`// …`) or before editing; otherwise go straight to `rhei_impact`, `rhei_expand`, or bounded reads outside that range.
- **Skip `rhei_orient`** when the exact file is named, on tiny 1-file edits, or on general chat. Keep `Grep` for exact literal strings, error codes, or regexes.
- **Always pass a concrete `goal`** (never `{}`). Sub-agents: pass `onboard=true`. If MCP is unavailable, run `"$HOME/.local/bin/rhei" --repo <path> --format agent onboard|orient|impact|gate`.

## 2. Tool Map (Pick the Narrowest Call)

| Need | MCP Tool / CLI |
| --- | --- |
| Map files, AST slices, cautions & layer rules | `rhei_orient(goal)` |
| Walk connected AST/call neighborhood | `rhei_expand(seeds)` |
| Blast radius, callers, covering tests & pre-edit shock check | `rhei_impact(targets, depth=2[, imagine_op=...])` |
| Direct graph queries (`callers\|callees\|symbols\|map\|services`) | `rhei_graph(op, target)` |
| Indexed search (`code\|symbols\|docs\|mem\|all`) | `rhei_search(query, mode)` |
| Recall anchored cautions, decisions & invariants | `rhei_memory_recall(target="path#sym" \| query="...")` |
| Record caution, decision, idea, or verdict | `rhei_record(action="memory_add", kind="caution"\|"decision"\|"idea", ...)` |
| Status, morning cards, session trail, health, gates, finish | `rhei_review(view=...)` |

## 3. Core Workflows

- **Before changing shared APIs:** Run `rhei_impact(targets, depth=2)` (and `imagine_op="mutate_signature"|"mutate_semantics"|"rename_or_move"|"delete_symbol"` for a zero-disk shock check).
- **Memory & drift:** Recall with `rhei_memory_recall(target="path#symbol")` (never `path=`). Record durable traps with `rhei_record(action="memory_add", kind="caution"|"decision"|"idea", anchor="path#symbol", body="...")`. Verify drifted anchors with `rhei mem check` before running `rhei mem reanchor`.
- **Raw session trail (`!drifted` summaries are pointers — verify live code or raw session events):** Search raw events with `rhei_review(view="trail_search", query="a OR b", ...)` (`after_seq` requires `episode`, strict `>`), then read verbatim events via `rhei_review(view="trail_slice", episode="...", from_seq=..., to_seq=...)`.
- **Dream & Truth Gate:** Check `rhei_review(view="morning")` for drift-verified action cards, `rhei_review(view="health", sweep=...)` for sweeps, and `rhei_review(view="gate_check")` or `rhei_review(view="finish", verify_cmd=["..."])` before merge.

First-time install or harness wiring: run `rhei setup --non-interactive` (or install via `brew install rhei-team/tap/rhei` / `curl -fsSL https://rhei.team/install.sh | sh`).
