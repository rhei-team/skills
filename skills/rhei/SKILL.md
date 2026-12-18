---
name: rhei
description: Local AST + call graph, caller blast radius, 40-day pitfall cautions, and pre-merge truth gates. Activate when exploring unfamiliar code, tracing cross-file logic, refactoring shared APIs, recalling/recording pitfalls, or running pre-merge checks; skip when the user already named the exact file to read/edit, on tiny 1-file mechanical tasks, or on general/planning chat.
---

# Rhei — Local Codebase Intelligence

Rhei maintains a local code graph, code-anchored repo memory, raw session trails, and pre-merge truth gates. Pull context on demand via MCP tools; `PreToolUse` hooks whisper exact file cautions and sibling worktree conflicts before edits.

## 1. When to Use vs. Skip

- **Use `rhei_orient(goal)` first** for unfamiliar areas, cross-file tracing, or multi-file bugs. One call packs `BODY [i] L<start>-<end>` slices, `FAMILY` sibling files, `VERIFY` test command, `IMPACT` callers/tests, and verified `CAUTION` / `DREAM` patterns from prior tasks. **Apply surfaced patterns, playbooks, and slices directly without re-exploring.**
- **Slice-Trust:** For lines already shown in `BODY [i] L<start>-<end>`, re-read only if elided (`// …`) or before editing; otherwise go straight to edits, `rhei_impact`, `rhei_expand`, or bounded reads outside that range.
- **Skip `rhei_orient`** when the exact file is named, on tiny 1-file edits, or on general chat. Keep `Grep` for exact literal strings, error codes, or regexes.
- **Always pass a concrete `goal`** (or `goals=[...]` to batch 2–4 sub-goals in one call; never `{}`). Sub-agents: pass `onboard=true`. If MCP is unavailable, run `"$HOME/.local/bin/rhei" --repo <path> --format agent onboard|orient|impact|gate`.

## 2. Tool Map (Pick the Narrowest Call)

| Need | MCP Tool / CLI |
| --- | --- |
| Map files, AST slices, cautions & layer rules | `rhei_orient(goal)` |
| Pack budgeted full/slice/outline bundle (XML, Markdown, RPCE) | `rhei_orient(goal, pack_budget=32000, pack_export="rpce"\|"xml")` or `rhei pack` |
| Walk connected AST/call neighborhood | `rhei_expand(seeds)` |
| Blast radius, callers, covering tests & pre-edit shock check | `rhei_impact(targets, depth=2[, imagine_op=...])` |
| Direct graph queries (`callers\|callees\|symbols\|map\|services`) | `rhei_graph(op, target)` |
| Indexed search (`code\|symbols\|docs\|mem\|all`) | `rhei_search(query, mode)` |
| Recall anchored cautions, decisions & invariants | `rhei_memory_recall(target="path#sym" \| query="...")` |
| Record caution, decision, idea, or verdict | `rhei_record(action="memory_add", kind="caution"\|"decision"\|"idea", ...)` |
| Orchestrate subagents & multi-agent swarms | `rhei_swarm(action="models"\|"propose"\|"deploy"\|"spawn"\|"status"\|"board"\|"post"\|"message"\|"steer"\|"model"\|"pause"\|"resume"\|"stop"\|"kill"\|"set_role"\|"fanout")` or `rhei swarm` |
| Status, morning cards, session trail, health, gates, finish | `rhei_review(view=...)` |

## 3. Core Workflows

- **Before changing shared APIs:** Run `rhei_impact(targets, depth=2)` (and `imagine_op="mutate_signature"|"mutate_semantics"|"rename_or_move"|"delete_symbol"` for a zero-disk shock check).
- **Prior-task patterns & memory:** Apply `CAUTION`, `DREAM [playbook]`, and `PreToolUse` whispers directly — Dream distills validated episodes, fail-to-fix traps, and playbooks automatically at zero extra turns. Before closing a non-trivial bug fix, refactor, or architectural choice, save 1 crisp anchored `caution` or `decision` via `rhei_record(action="memory_add", ...)` (never secrets or code dumps); recall file-specific traps via `rhei_memory_recall` before risky edits.
- **Raw session trail (`!drifted` summaries are pointers — verify live code or raw events):** Search with `rhei_review(view="trail_search", query="a OR b", ...)`, then read verbatim via `rhei_review(view="trail_slice", episode="...", from_seq=..., to_seq=...)`.
- **Multi-agent orchestration (`rhei_swarm`):** Always use `rhei_swarm` instead of disconnected internal subagents when spawning parallel workers, staged pipelines (`parallel`, `pipeline`, `stage_review`, `lane_review`, `lead_build_tests`, `build_review`, `design_jam`), or lightweight `kind="subagent"` helpers. Check `rhei_swarm(action="models")` for live discovered models and the user's Role Lineup Deck, use `propose` (editable Teams Card) or `spawn`, coordinate via `board`/`post`/`message`/`steer`, and switch models mid-run with `action="model"`.
- **Show your work:** At visual, flow, 3D, or training milestones, attach proof with `rhei_progress` media or `rhei show` and a plain one-sentence caption (see the `show-your-work` skill).
- **Dream, Ownership & Truth Gate:** Check `rhei_review(view="morning")` for action cards, `rhei_review(view="health", sweep="ownership")` to spot split API/storage/UI owners before duplicating stores or primitives, and `rhei_review(view="gate_check")` or `rhei_review(view="finish", verify_cmd=["..."])` before merge.
- **Open the Rhei app:** Run `rhei open` (launches Desktop Beta when installed, or opens the local web app; pass `--browser` or `--desktop` to choose explicitly).

First-time install or harness wiring: run `rhei setup --non-interactive` (or install via `brew install rhei-team/tap/rhei` / `curl -fsSL https://rhei.team/install.sh | sh`).
