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
| Make, read & change pages with tabs, their Atlas, boards and slides (below) | `rhei_canvas(action="create"\|"read"\|"patch"\|"outline"\|"tab_create"\|"deck_create"\|...)` |
| Build, fill, open & debug saved live apps (Section 4) | `rhei_app(action="new"\|"write"\|"edit"\|"preview"\|"patch"\|"state"\|"errors"\|"open"\|"list")` or `rhei app` |
| See and drive the Rhei app after you changed its code (Section 5) | `rhei drive` (CLI only) |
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
- **Show your work:** At visual, flow, 3D, or training milestones, attach proof with a plain one-sentence caption (Section 5). Pages, boards and slides need none.
- **Dream, Ownership & Truth Gate:** Check `rhei_review(view="morning")` for action cards, `rhei_review(view="health", sweep="ownership")` to spot split API/storage/UI owners before duplicating stores or primitives, and `rhei_review(view="gate_check")` or `rhei_review(view="finish", verify_cmd=["..."])` before merge.
- **Open the Rhei app** when the person asks for it: `rhei open` (launches Desktop Beta when installed, or opens the local web app; pass `--browser` or `--desktop` to choose explicitly).
- **Mercury** is the assistant built into the Mac app. The person opens it with ⌥Space, and it works in Rhei and other Mac apps, showing its steps and asking before sensitive ones. It is a preview, off by default in release builds and not on the phone. It has no `rhei` command or MCP tool, so never offer to start or control it.

## Pages, Boards & Slides

The person reads these in Rhei, on the Mac and on the phone, and comments on them there. So when they ask for a page, guide, course, plan, report, board or presentation, make it with `rhei_canvas`. Write an `.html`, `.md` or `.pptx` file only when they ask for a file.

- **How to write one:** call `rhei_canvas(action="create")` without `markdown` first. The answer shows one page that uses everything: tabs and tabs in tabs, badges for how far something is, days, tables, drawings, diagrams, charts, and small apps a person can play with.
- **How something works: draw it.** Three levels, take the lowest that explains it. *Still*: a `drawing` fence with one `<svg viewBox>`. *Steps*: `step 1: …` lines above it and `data-step="1"` on what comes with each, the usual form on a page to learn from, with a `check` below it. *Play*: a live app with `ui.svg` when changing a value teaches more than looking.
- **A short page is one call. Several sections: write the outline first** (`create` with one line per section in brackets, `[Title: what it will say]`, in a page with tabs below its `# Name`), then fill one to three parts per call. The person watches it grow.
- **A course, or any topic with several parts:** make a page with tabs. The roadmap table goes in front (topic, status, by when), and each tab has a drawing with steps, something to try (sliders or 3D) and a `check`. Then make its **Atlas**: `rhei_canvas(action="create", kind="atlas", id="<page>")`. That is a board with a card for each tab, its drawings, small apps and 3D beside it, and arrows in the order of the tabs. Each card opens just its tab, and the page has a button back to the Atlas. After the page changed, the same call brings the Atlas up to date and keeps what the person moved.
- **What a board can hold:** sticky notes, drawings (`put_drawing`), live apps and 3D (`add_node` with `app`), cards that open a page at one tab (`add_node` with the link `rhei://doc/<page>#<tab>`) and arrows between them (`connect_labeled`). `create kind="board"` without `items` shows each call.
- **The answer is the check.** It names every tab, table, drawing, diagram, chart and small app that is on the page, and what can't be shown, with its line. Rhei fits them to the window and the phone. Fix what it names, then stop and tell the person in a sentence or two: they have it open already.
- **No reading back, no second round.** When the answer says nothing is left to come, the page is done. `outline` and `read` are for later, when somebody else changed it. To try something, use the page you are writing, and leave no test pages behind.
- **It is not a web page.** Never open a page, board or presentation in a browser, take screenshots of it, call Rhei's local address or read `~/.rhei/canvas.token`.
- **Change only what was asked:** `read` it, then `patch` the lines or `tab_update` the tab. The rest, and what the person wrote, stays as it is.
- **Comments** (`comment_list`, `comment_reply`): answer where they were asked, short.

## 4. Diagrams & Live Apps Inside a Chat Reply

Rhei's desktop chat renders **`mermaid`** blocks as native interactive diagrams (editable flowcharts, sequences, states, mind maps) and **`rhei-app`** blocks as live interactive apps (Transmute). **Never draw box-art ASCII diagrams (`+---+`, `┌─┐`, ```` ```text ```` mockups) in Rhei chat:**

- **Flows, architecture, states, sequences, mind maps:** emit a `mermaid` block (`flowchart LR/TD`, `sequenceDiagram`, `stateDiagram-v2`, `mindmap`).
- **How something works, looks or moves:** emit a `drawing` block. The person walks through its steps, points at a named part and comments on it, on a page, on a board and here:

```drawing
title: One step downhill
step 1: The slope says where down is.
step 2: The step goes that way.
<svg viewBox="0 0 560 170"><path data-part="hill" d="M20 20Q280 280 540 20" fill="none" stroke="ink"/><g data-step="1"><path data-part="slope" d="M100 60L150 100" stroke="accent"/><text x="160" y="76">slope</text></g><circle data-part="next" data-step="2" cx="190" cy="122" r="8" fill="accent"/></svg>
```

  Colours by name, so it fits light and dark: `ink`, `muted`, `border`, `accent`, `accent-soft`, `card`, `bg`, `on-accent`, `ok`, `warn`, `danger`. No scripts, no pictures from the web, no fonts. Letters 13 or larger. On a page the answer says which words overlap or stick out, and where a small picture of it lies.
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

A `rhei-app` block lives in one reply. When the person will reopen the app, or it needs 3D, motion or its own logic, make it with `rhei_app`. One call creates it, opens it beside the chat and gives you the block that shows it anywhere:

`rhei_app action=new slug=orbit title="Orbit" content=<index.js>` (CLI: `rhei app new orbit --title "Orbit" --content-file orbit.js`)

```js
const ui = require("@rune/ui");
let s = { size: 1 };
module.exports = {
  render: (view) => ui.col({ w: "full", gap: 12 }, [
    ui.scene3d({ key: "scene", h: 260, spin: 20, objects: [
      { shape: "box", size: s.size, color: "accent" },
      { shape: "torus", size: 2.4, turn: [70, 0, 0], color: "muted" }] }),
    ui.box({ key: "grow", px: 12, py: 6, radius: 8, fill: "accent", onPress: () => { s.size += 0.2; } },
      [ui.text("Grow", { color: "on-accent" })]),
  ]),
  saveHotState: () => s,
  loadHotState: (saved) => { if (saved) s = { ...s, ...saved }; },
};
```

| Kind | Best for | Saved in |
| --- | --- | --- |
| JS (`content` is JavaScript, or `tier="3d"`) | 3D, motion, games, several views, custom logic | `.rhei/transmute/<slug>/index.js` in the repo |
| JSON (`content` is JSON, or nothing) | One page of the controls above | `.rhei/transmute/<slug>/artifact.json` |
| HTML (`content` is HTML) | Only when it must be a web page. It opens in the browser, sandboxed: no network, no storage | `.rhei/transmute/<slug>/index.html` |

- **Drawing (JS):** `ui.row`, `ui.col`, `ui.box`, `ui.text` with `gap`, `pad`, `fill`, `radius`, `border`, `size`, `weight`, `color`, `onPress`, `onDrag`. Colours: `text`, `muted`, `accent`, `on-accent`, `card`, `border`, or `#hex`. No files, no network.
- **3D:** `ui.scene3d({ key, h, camera: { yaw, pitch, distance }, light: { from, ambient }, spin, objects })`. Shapes: `box`, `sphere`, `cylinder`, `cone`, `torus`, `plane`, `line` (`points`, `arrow`), `mesh` (`points`, `faces`), each with `at`, `size`, `turn`, `spin`, `color`, `opacity`, `name`. For `.glb` files in the repo or `.rhei/artifacts/`, use `ui.model3d({ src: "assets/model.glb", key, h })`. Export the file again and it changes in place, seen from where the person left it.
- **Look into it:** both take `explode` (0 to 1), `shading` (`lit`, `clay`, `wireframe`), `preset` (`iso`, `front`, `side`, `top`), `turntable`, `controls: true` (a small bar for all of these), `distance: "fit"` (`camera.around: [[x, y, z], …]` when only these places have to be in the picture), `selected` and `onPartPress: (name) => …`. People drag to look around and double-click to get back.
- **2D and simulations:** `ui.svg({ w: view.width, markup: `<svg viewBox="0 0 560 300">…</svg>`, onPartPress: (part) => … })`, or `paths`, `shapes` and `texts` as lists. The same colours, `data-part` names and rules as in a `drawing`. `view.width` is how wide the place is, from a phone to a full page. `ui.slider({ key, label, value, min, max, step, onChange })` for the value they change. `starter="play"` gives a whole one: a car on a hill with a learning rate.
- **State:** what `saveHotState` returns survives every edit and restart. A broken edit never replaces the running app.
- **Show it anywhere:** put `{"app":"orbit"}` in a `rhei-app` block on a page or in a reply, `app={"app":"orbit"}` on a board card, or in a slide's `<script type="application/rhei-app">`. Add `"state":{"size":2}` to begin there with other settings: every place keeps its own. A small script can also stand in the block itself, with `// title: Orbit` as its first line. People move an app between a page and a board, and it keeps running as they left it.
- **Six are there already:** `code-city-blast`, `exploded-cad-studio`, `coupled-physics-lab`, `transformer-3d`, `queue-storm-lab` and `swarm-war-room`. Show one by its name, such as `{"app":"transformer-3d","state":{"mode":"MLA"}}`. `rhei app list` says what each is for. The first edit makes it the person's own.

1. **Change:** `rhei app edit <slug> --target "old" --replacement "new"` changes the first match; `rhei app write <slug> --content-file <path>` replaces the file. An open app shows each save in under 50 ms.
2. **Check:** the answer to new, write and edit says what overlaps, runs out of its place or does not run, and `rhei app preview <slug>` draws it again as a small picture, on a page and on a phone, without a browser. `rhei app errors` lists what broke while people used it. Fix that before you call it done.
3. **Reuse:** `rhei app list` finds saved apps, `rhei app open <slug>` shows one, `rhei app state <slug> [--patch '{"key":1}']` reads or sets what it holds.

To let people watch a JSON app fill in, pass `items=["..."]` with `new`, then fill each part with `action="patch"` and `ops`; the reply to `new` shows the format.

## 5. Check and Show UI Work (Screenshots, Motion, Video)

This is for an app whose code you changed. It is not for pages, boards and slides made with `rhei_canvas`: the answer of the tool is their check, and the person already has them open.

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
