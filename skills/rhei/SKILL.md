---
name: rhei
description: Pages, boards and slides the person reads in Rhei, plus local AST + call graph, caller blast radius, 40-day pitfall cautions, pre-merge truth gates, and `rhei_swarm` sub-agent/swarm orchestration. Activate when asked to make or change a page, guide, course, plan, report, doc, board, diagram or presentation (instead of writing an .html or .md file), and when exploring unfamiliar code, tracing cross-file logic, refactoring shared APIs, spawning sub-agents or swarms, recalling/recording pitfalls, running pre-merge checks, building live Rhei apps, or checking and showing UI changes; skip when the user already named the exact file to read/edit, on tiny 1-file mechanical tasks, or on general chat.
---

# Rhei — Local Codebase Intelligence

Rhei maintains a local code graph, code-anchored repo memory, raw session trails, and pre-merge truth gates. Pull context on demand via MCP tools; `PreToolUse` hooks add short pointers only when they apply (cautions, test filters, sibling worktree conflicts, similar code).

## 1. When to Use vs. Skip

- **Use `rhei_orient(goal)` first** for unfamiliar areas, cross-file tracing, or multi-file bugs. One call packs `BODY [i] L<start>-<end>` slices, `FAMILY` sibling files, `VERIFY` test command, `IMPACT` callers/tests, and verified `CAUTION` / `DREAM` patterns from prior tasks. Work from the surfaced patterns, playbooks, and slices instead of exploring the same ground again; re-check a caution against live code when it is marked drifted.
- **Slice-Trust:** For lines already shown in `BODY [i] L<start>-<end>`, re-read only if elided (`// …`) or before editing; otherwise go straight to edits, `rhei_impact`, `rhei_expand`, or bounded reads outside that range.
- **Skip `rhei_orient`** when the exact file is named, on tiny 1-file edits, or on general chat. Keep `Grep` for exact literal strings, error codes, or regexes.
- **Pass a concrete `goal`** (or `goals=[...]` to batch 2–4 sub-goals in one call); an empty call has nothing to rank against. Sub-agents: pass `onboard=true`. If MCP is unavailable, run `"$HOME/.local/bin/rhei" --repo <path> --format agent onboard|orient|impact|gate`.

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
| Make, read & change pages with tabs, boards and slides (below) | `rhei_canvas(action="create"\|"read"\|"patch"\|"outline"\|"tab_create"\|"deck_create"\|...)` |
| Build, fill, open & debug saved live apps (Section 4) | `rhei_app(action="new"\|"write"\|"edit"\|"patch"\|"state"\|"errors"\|"open"\|"list")` or `rhei app` |
| See and drive a Rhei window (Section 5) | `rhei drive` (CLI only) |
| Attach screenshots or clips as proof | `rhei_progress(media=[...])` or `rhei show` |
| Wait for a free build slot | `rhei builds wait` (CLI only) |
| Status, morning cards, session trail, health, gates, finish | `rhei_review(view=...)` |

## 3. Core Workflows

- **Before changing shared APIs, state stores, settings, or provider/platform adapters:** Run `rhei_impact(targets, depth=2)` and `rhei_graph(op="callers", target=...)` on every store, persisted file, cache, or contract you write (and `imagine_op="mutate_signature"|"mutate_semantics"|"rename_or_move"|"delete_symbol"` for a zero-disk shock check). Update **every reader, mirror, UI surface, and sibling adapter/driver** in the same pass — never patch only one side or one provider.
- **Run the tests that cover your change first:** `rhei_impact(targets, depth=2)` lists them as `TEST` lines (CLI: `rhei impact <target> --max-tests 0` shows all). Start there instead of the full suite, and check any blind spots it names. Run the full suite only when the project requires it.
- **Queue heavy Cargo builds:** When other agents are compiling, prefix yours: `rhei builds wait && cargo test ...`. It waits its turn, for 90 seconds at most by default. `rhei builds` shows what is running.
- **Prior-task patterns & memory (always close the loop):** Apply `CAUTION`, `DREAM [playbook]`, and `PreToolUse` whispers directly — Dream distills validated episodes, fail-to-fix traps, and playbooks automatically at zero extra turns. Recall file-specific traps via `rhei_memory_recall` before risky edits. Whenever you fix a **stale-state, cross-file sync, parity, or race bug** — especially on a file with no caution yet — **always** save 1 crisp anchored `caution` or `invariant` via `rhei_record(action="memory_add", ...)` naming the required sibling files/stores before finishing so future agents get it automatically in `PreToolUse` and `orient`; skip it on routine mechanical edits, and never store secrets or code dumps.
- **Raw session trail (`!drifted` summaries are pointers — verify live code or raw events):** Search with `rhei_review(view="trail_search", query="a OR b", ...)`, then read verbatim via `rhei_review(view="trail_slice", episode="...", from_seq=..., to_seq=...)`.
- **Multi-agent orchestration (`rhei_swarm`):** Delegate when pieces are independent and large enough to outweigh the briefing; do small or tightly coupled work yourself. When you do delegate, use `rhei_swarm` rather than your harness's built-in subagents, which Rhei cannot see, steer, or stop. It covers parallel workers, staged pipelines (`parallel`, `pipeline`, `stage_review`, `lane_review`, `lead_build_tests`, `build_review`, `design_jam`), and lightweight `kind="subagent"` helpers. Check `rhei_swarm(action="models")` for live discovered models and the user's Role Lineup Deck, use `propose` (editable Teams Card) or `spawn`, coordinate via `board`/`post`/`message`/`steer`, and switch models mid-run with `action="model"`.
- **Show your work:** At visual, flow, 3D, or training milestones, attach proof with a plain one-sentence caption (Section 5).
- **Dream, Ownership & Truth Gate:** Check `rhei_review(view="morning")` for action cards, `rhei_review(view="health", sweep="ownership")` to spot split API/storage/UI owners before duplicating stores or primitives, and `rhei_review(view="gate_check")` or `rhei_review(view="finish", verify_cmd=["..."])` before merge.
- **Open the Rhei app:** Run `rhei open` (launches Desktop Beta when installed, or opens the local web app; pass `--browser` or `--desktop` to choose explicitly).
- **Mercury** is the assistant built into the Mac app. The person opens it with ⌥Space, and it works in Rhei and other Mac apps, showing its steps and asking before sensitive ones. It is a preview, off by default in release builds and not on the phone. It has no `rhei` command or MCP tool, so never offer to start or control it.

## Pages, Boards & Slides

The person reads these in Rhei, on the Mac and on the phone, and comments on them there. So when they ask for a page, guide, course, plan, report, board or presentation, make it with `rhei_canvas`. Write an `.html`, `.md` or `.pptx` file only when they ask for a file.

- **How to write one:** call `rhei_canvas(action="create")` without `markdown` first. The answer shows one page that uses everything: tabs and tabs in tabs, badges for how far something is, days, tables, diagrams, charts, and small apps a person can play with.
- **One call makes the whole page.** Afterwards `action="outline"` shows what is there, so check it once against what was asked.
- **Change only what was asked:** `read` it, then `patch` the lines or `tab_update` the tab. The rest, and what the person wrote, stays as it is.
- **Comments** (`comment_list`, `comment_reply`): answer where they were asked, short.

## 4. Diagrams & Live Apps Inside a Chat Reply

Rhei's desktop chat renders **`mermaid`** blocks as native interactive diagrams (editable flowcharts, sequences, states, mind maps) and **`rhei-app`** blocks as live interactive apps (Transmute). **Never draw box-art ASCII diagrams (`+---+`, `┌─┐`, ```` ```text ```` mockups) in Rhei chat:**

- **Flows, architecture, states, sequences, mind maps:** emit a `mermaid` block (`flowchart LR/TD`, `sequenceDiagram`, `stateDiagram-v2`, `mindmap`).
- **Interactive UI concepts, comparisons, calculators, or choices** (use only when touching a control or choice helps; otherwise write prose): emit a `rhei-app` JSON block (one control per line):

```rhei-app
{"title":"Habit loop","widgets":[
{"type":"slider","id":"reps","label":"Reps this week","min":0,"max":10,"value":4},
{"type":"ring","id":"habit","label":"Habit","loop_kind":"reinforcing","center_value":"reps","center_label":"reps","progress":"reps * 10","nodes":[{"id":"cue","label":"Cue"},{"id":"act","label":"Act","detail":"{{reps}} done","active_when":"reps > 0"},{"id":"win","label":"Win","active_when":"reps >= 7","tone":"ok"}]},
{"type":"diagram","id":"flow","label":"Next step","source":"flowchart LR\n  P[\"Practice ({{reps}})\"] --> L[\"Level up\"]","active_when":{"L":"reps >= 7"}}]}
```

- **Controls:** `slider`, `checkbox`, `vote_counter`, `metric_input`, `checklist_item`, `status_select` (`options`, `selected`), `text_entry`.
- **Live results:** `value` (`formula`, `unit`), `chart` (`kind`, `points`), `table` (`columns`, `rows`), `diagram`, `ring`, and `button` (`label`, `action`), which only drafts a message for the person to send.
- **`diagram`:** Mermaid in `source`, with `{{formula}}` for live text. `active_when` lights a box by its id; `status_when` picks its colour (`ok`, `warn`, `danger`, `accent`, `muted`, or a formula that answers with one).
- **`ring`:** up to 12 `nodes`, for loops, habits and skill progress. `loop_kind` is `orbit`, `reinforcing`, `balancing` or `progression`; `progress` is 0 to 100.
- Formulas use other ids, `+ - * /`, comparisons and `if()`. At most 24 controls and 24 KB. Say the answer in prose too.

### Apps That Stay (`rhei_app` / `rhei app`)

A `rhei-app` block lives in one reply. When the person will reopen the app, or it needs several views, save it yourself and never ask where to put the file:

| Kind | Best for | Saved in |
| --- | --- | --- |
| JSON (default) | One page of the controls above | `.rhei/transmute/<slug>/artifact.json` in the repo |
| JS (`tier="js"`) | Several views or custom logic | `~/.rhei/plugins/<slug>/` (`plugin.toml` + `index.js`) |

1. **Create:** `rhei app new <slug> --title "..."` (add `--tier js` for JS, here and in every later call on that app).
2. **Fill:** `rhei app write <slug> --content-file <path>` replaces the file; `rhei app edit <slug> --target "old" --replacement "new"` changes the first match. An open app picks up each save in under 50 ms.
3. **Show and check:** `rhei app open <slug>` shows it in the desktop side panel, then `rhei app errors` lists what broke. Fix that before you call it done.
4. **Reuse:** `rhei app list` finds saved apps; `rhei app state <slug> [--patch '{"key":1}']` reads or updates shared data.

To let people watch a JSON app fill in, pass `items=["..."]` with `new`, then fill each part with `action="patch"` and `ops`; the reply to `new` shows the format.

## 5. Check and Show UI Work (Screenshots, Motion, Video)

**Drive Rhei's own Mac window with `rhei drive`:**

- **Start:** `rhei drive launch --quiet` opens an isolated Rhei window behind your other apps. Run the `export RHEI_DRIVE_SOCK=...` line it prints so later commands reach that window.
- **Look:** `rhei drive inspect [--filter <text>]` prints what the window is showing; `rhei drive shot [--out <path>]` saves a PNG and prints its path. Open the image and look at it.
- **Check motion:** `rhei drive filmstrip [--sec 2 --fps 3 --cols 3 --after-click <target>]` saves timed frames as one labelled PNG, for animation, freezes or scroll transitions.
- **Act:** `rhei drive click <key | x,y | #N>`, `type`, `key`, `scroll` and `resize`. If the window reports that it does not accept an input, say so instead of assuming it landed.

**Record a 5 to 15 second clip when a flow or animation changed.** `rhei drive` saves pictures, not video, so use the system recorder:

- **Mac app:** `screencapture -x -v -V 10 -R <x,y,w,h> clip.mov` records 10 seconds of that screen area. The window must be in front, so start Rhei with `rhei drive launch --no-quiet`. Keep other windows out of the area.
- **iOS Simulator:** `xcrun simctl io booted recordVideo --codec=h264 clip.mov` records until you stop it with Ctrl-C (`kill -INT <pid>` from a script). For stills: `xcrun simctl io booted screenshot after.png`.

**Attach the proof:** use `rhei_progress(kind="output", text="...", media=[{"path":"clip.mov","caption":"..."}])`, or `before_media_path` and `after_media_path` for a before/after pair. Without MCP: `rhei show before.png after.png --caption "..." --topic <slug>`. Up to 4 files, 16 MB each, clips up to 15 seconds (MP4, MOV, WebM). See the `show-your-work` skill for what to capture and what never to show.

First-time install or harness wiring: run `rhei setup --non-interactive` (or install via `brew install rhei-team/tap/rhei` / `curl -fsSL https://rhei.team/install.sh | sh`).
