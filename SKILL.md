---
name: vlog-mcp
description: >
  How to create developer videos and documentation recordings using the VlogMCP MCP server.
  Use this skill whenever the user wants to document their work: devlogs, bug fix walkthroughs,
  feature demos, incident postmortems, code reviews, tutorials, or any screen recording session.
  Also trigger on: "запиши девлог", "задокументируй фичу", "сними как я работаю", "покажи баг",
  "запись экрана", "сделай постмортем", vlog, screencast, demo, diff, devlog, mp4, TTS, нарратор,
  таймлайн, рендер. When the user says they fixed a bug, shipped a feature, had an incident, or
  wants to record themselves working — this skill applies. Use it proactively.
---

# VlogMCP Skill

VlogMCP turns development work into short MP4 videos. The primary use case is **documenting what
you just did** — a bug fix, a new feature, a postmortem. Think "async Loom, but AI-assembled."

---

## Pick your scenario

| Situation | Scenario |
|-----------|----------|
| Fixed a bug | → [Bug Fix Devlog](#bug-fix-devlog) |
| Shipped a feature | → [Feature Demo](#feature-demo) |
| Production incident / outage | → [Incident / Postmortem](#incident--postmortem) |
| Want to explain something step by step | → [Tutorial](#tutorial) |
| Recording yourself work in real time | → [Live Screen Recording](#live-screen-recording) |
| Building a project from scratch by user instructions | → [Project Devlog](#project-devlog) |
| None of the above | → [General Algorithm](#general-algorithm) |

---

## Bug Fix Devlog

**Goal**: show what broke, why, and how you fixed it. Proof of the fix at the end.

**What to capture and in what order:**

```
Segment 1 — The Problem (0–12s)
  Background: vlog_terminal_capture of the error/stack trace
              OR vlog_code_snapshot of the broken code
  Overlay:    title text "Bug: <short description>"
  TTS:        "Сегодня словил вот такой баг..."

Segment 2 — The Fix (12–28s)
  Background: vlog_code_diff  ← the actual patch, before vs after
  Overlay:    branding.body text explaining WHY this fix works
  TTS:        "Проблема была в том, что..."

Segment 3 — Proof (28–40s)
  Background: vlog_terminal_capture of tests passing / behavior fixed
  Overlay:    title "Fixed ✓"
  SFX:        sfx_success at the start of this segment
  TTS:        "После патча всё заработало"
```

**Assets to generate:**
- `vlog_tts_generate` — narration gluing the three segments
- `vlog_terminal_capture` — the error AND the passing tests
- `vlog_code_diff` — the patch (paste before/after code)
- `vlog_code_snapshot` — optionally, the root-cause code

**Recommended audio:** `mus_lofi_focus` at vol 0.12 throughout, `duck_main` for narration.

**Total duration:** 35–50s. Keep it tight — one bug, one fix, one proof.

---

## Feature Demo

**Goal**: show what you built, how it works, and why it matters.

**What to capture:**

```
Segment 1 — What was built (0–10s)
  Background: vlog_code_snapshot of the key new function/class/component
  Overlay:    title text with feature name
  TTS:        "Сегодня запилил <X>..."

Segment 2 — How it works (10–25s)
  Background: vlog_code_diff  ← what changed vs before (git diff style)
              OR cutaway: cut_code_scroll for ambient "coding" feel
  Overlay:    branding.body text with 1–2 key design decisions
  TTS:        "Под капотом это работает так..."

Segment 3 — It works (25–40s)
  Background: vlog_terminal_capture of demo output / test results
              OR vlog_screenshot_take of the running UI
  Overlay:    plate "section_card" with "Result"
  SFX:        sfx_success
  TTS:        "Вот как выглядит результат"

Segment 4 — Wrap (40–50s)  [optional]
  Background: solid color bg (#1a1a2e)
  Overlay:    plate "cta_card" with next steps or repo link
  Music:      fade out
```

**Key decision — diff vs snapshot:**
- Use `vlog_code_diff` when the interesting thing is *what changed*
- Use `vlog_code_snapshot` when the interesting thing is *how the new code looks*
- Use both in different segments if both matter

**Diagram option:** if the feature has architecture worth explaining, add
`vlog_diagram_create` (type: `bar_chart` for perf comparison, `table` for API shape).

---

## Incident / Postmortem

**Goal**: async postmortem. What happened, impact, root cause, resolution.

**Structure — use section cards to mark phases:**

```
Segment 1 — "Что случилось" (0–8s)
  Background: solid color bg (#2d1b1b — dark red)
  Overlay:    plate "section_card" with "Инцидент: <date>"
  TTS:        brief description of the event

Segment 2 — "Симптомы" (8–20s)
  Background: vlog_terminal_capture — production logs, error spike
              OR vlog_screenshot_take of monitoring dashboard
  Overlay:    branding.body with impact (uptime %, users affected)
  Meme:       meme_this_is_fine at corner (x=right-20, y=bottom-80) — optional levity
  TTS:        "В <time> начали сыпаться ошибки..."

Segment 3 — "Причина" (20–32s)
  Background: vlog_code_snapshot or vlog_code_diff — the bad code
  Overlay:    title "Root Cause"
  TTS:        "Корень проблемы был в..."

Segment 4 — "Решение" (32–45s)
  Background: vlog_code_diff — the fix
              OR vlog_terminal_capture of the fix being deployed
  Overlay:    plate "section_card" with "Resolution"
  SFX:        sfx_success
  TTS:        "Откатились/пофиксили через <N> минут"

Segment 5 — "Action items" (45–55s)  [optional]
  Background: solid color (#0d2137)
  Overlay:    vlog_diagram_create type=table with follow-up tasks
  TTS:        "Чтобы это не повторилось..."
```

**Tone tip:** postmortems should be factual, not blame-y. Keep the TTS neutral.

---

## Tutorial

**Goal**: step-by-step guide. Each segment = one step.

**Structure:**

```
Segment N — Step N
  Background: vlog_terminal_capture of the command being run
              OR vlog_code_snapshot of the code to write
  Overlay (top): branding.title "Step N: <action>"
  Overlay (bottom): branding.caption "[ N / total ]"  ← step counter
  TTS: explain what this step does and why
```

**Rules for good tutorials:**
- One action per segment. Don't cram two steps into one.
- Always show the terminal output after a command, not just the command itself.
- If a step requires specific code, use `vlog_code_snapshot` — don't describe it in TTS.
- Add `sfx_success` after the final step.
- Use `vlog_timeline_add_lower_third` at the start with your name/role.

**Step counter:** use a `branding.caption` text overlay showing `[ N / total ]`.

---

## Live Screen Recording

**Goal**: capture a real work session and turn it into a narrated video.

**Phase 1 — Capture:**
```
1. vlog_project_create
2. vlog_record_start              ← starts screen capture
3. vlog_log_event(type="marker")  ← call this at key moments during work
4. [user does their work]
5. vlog_record_stop               ← stops, returns raw clip asset_id
6. vlog_event_log_get             ← read timestamps of marked moments
```

**Phase 2 — Edit from recording:**
```
7. vlog_timeline_create(duration=<clip_duration>)
8. vlog_timeline_add_clip(asset_id=<raw_clip>, source_in=0, source_out=<duration>)
   ← or cut to specific segments using source_in/source_out
9. Add TTS narration over the recording
10. Add title/caption overlays at the marker timestamps
11. vlog_render
```

**When to cut:** use `vlog_event_log_get` to find timestamps of interesting moments.
Add a color_bg or cutaway over boring stretches rather than including raw silence.

**Narration strategy:** record first, then generate TTS that comments on what happened.
Don't try to narrate in real time — it's easier to retrospectively explain what the viewer sees.

---

## Project Devlog

**When**: user asks to build something from scratch and wants the process documented.
The agent is both **doing the work** and **recording it** simultaneously.

**Principle**: document decisions and milestones as they happen, not every line of code.
One segment per meaningful milestone, not per file or function.

**Phase 1 — Before starting:**
```
1. vlog_project_create
2. Generate intro assets:
   - vlog_diagram_create (type=table) — the plan: what features, in what order
   - vlog_tts_generate — "Сегодня строим X. Вот что будем делать..."
3. vlog_timeline_create — open-ended; extend as work progresses
```

**Phase 2 — During development (repeat per milestone):**

Each milestone = one segment. A milestone is a point where something meaningfully works:
first endpoint responds, auth works, tests pass, UI renders, etc.

```
Milestone segment:
  Background: vlog_code_snapshot of the key piece just written
              OR vlog_code_diff if this extends existing code
              OR vlog_terminal_capture if the milestone is "it runs / tests pass"
  Overlay:    branding.title with milestone name ("Auth ready", "DB schema done")
  TTS:        explain the decision made, not just what was written
              — why this approach, what alternatives were rejected, what was tricky
```

**What to capture at each milestone — choose by what's interesting:**
- Architecture decision made → `vlog_diagram_create` (table or schema)
- New module/function written → `vlog_code_snapshot`
- Refactored existing code → `vlog_code_diff`
- Command output / test run → `vlog_terminal_capture`
- UI appeared → `vlog_screenshot_take`

**Phase 3 — Final segment (it works):**
```
  Background: vlog_terminal_capture of the final demo / test suite
              OR vlog_screenshot_take of the running application
  Overlay:    plate "section_card" with project name
  SFX:        sfx_success
  TTS:        "Итого за <time>: вот что получилось и что можно улучшить"
```

**Pacing rules:**
- 3–5 milestones max. Merge small steps, split large ones.
- Each segment 10–20s. Total video 60–120s.
- Skip boilerplate (imports, config files, package installs) unless they reveal a decision.
- Narration explains *why*, not *what* — the viewer can read the code.

**Audio:** `mus_upbeat_intro` for start, switch to `mus_lofi_focus` during main development,
`sfx_success` at the final demo. All TTS with `duck_main`.

---

## General Algorithm

**When**: request doesn't fit any scenario above — a retrospective, a demo of something
already built, a code review, a presentation, or anything else.

**Step 1 — Identify the subject and the proof**

Before touching any tool, answer two questions:
- *What is this video about?* (one sentence)
- *What should the viewer see or understand by the end?* (the "aha moment")

These two answers define the first and last segments. Everything in between is the path from one to the other.

**Step 2 — Define the structure (3-act minimum)**

```
Segment 1 — Setup: what is this, why should the viewer care
Segment N — Payoff: the proof, the result, the demo, the conclusion
Segments 2..N-1 — The story: what happened / how it works / the steps
```

Map your content to this shape. If you have more material than fits:
cut to what supports the payoff, not what's chronologically complete.

**Step 3 — Choose a background asset for each segment**

Pick by what best *shows* (not tells) the segment's content:

| Content type | Background asset |
|---|---|
| Code being explained | `vlog_code_snapshot` |
| What changed | `vlog_code_diff` |
| Commands / output / logs | `vlog_terminal_capture` |
| UI / dashboard / screenshot | `vlog_screenshot_take` |
| Numbers / comparison / table | `vlog_diagram_create` |
| Transition / "working on it" | cutaway (cut_code_scroll, cut_thinking_pause, etc.) |
| Title card / phase break | solid color bg + plate overlay |

**Step 4 — Write narration before generating TTS**

Draft what each segment's TTS will say before calling `vlog_tts_generate`.
Good narration adds context the visual doesn't show — the *why*, the *so what*,
the decision behind the code. If the TTS just describes what's on screen, cut it.

**Step 5 — Build the timeline**

```
vlog_project_create(name=...)
[generate all assets first — tts, snapshots, diffs, captures]
vlog_timeline_create(duration=<total>)
[add backgrounds in order]
[add overlays: titles z=1-2, plates z=5, lower_third z=10]
[add audio: tts with duck_main, music at vol 0.12]
vlog_preview_frame at one point per segment
vlog_render
```

**Step 6 — Sanity check before render**

Call `vlog_timeline_inspect` and verify:
- Every second has a background (no gaps)
- TTS clips start 0.5s after their segment starts (not at 0)
- Music starts at 0 and spans the full duration
- z-order is consistent (text doesn't disappear behind images)

---

## What each asset is best for

| Asset | Best for |
|-------|----------|
| `vlog_code_diff` | Showing a patch — what changed and why |
| `vlog_code_snapshot` | Explaining a specific function or concept |
| `vlog_terminal_capture` | Commands, errors, test output, deploy logs |
| `vlog_screenshot_take` | UI before/after, monitoring dashboards |
| `vlog_diagram_create` | Architecture overview, perf numbers (bar_chart), API shape (table) |
| `vlog_tts_generate` | Narration gluing segments together |
| `vlog_record_start/stop` | Recording an actual work session live |

**Voice choice:** `coral` or `nova` for Russian-friendly narration with `gpt-4o-mini-tts`.
Add `instructions: "Speak calmly and professionally, like a senior engineer explaining to a colleague"`

---

## General timeline rules

- **Backgrounds tile end-to-end** — every second must have exactly one background
- **Overlays stack** — use z-index to layer them (text z=1, code z=2, lower_third z=10)
- **Audio duck** — always use `mix="duck_main"` for narration so music lowers under voice
- **Preview before render** — call `vlog_preview_frame(at_seconds=X)` at one frame per segment

---

## Critical field names

```
add_color_bg / add_image_bg  → duration        (NOT end)
add_cutaway                  → id              (NOT library_id)
add_meme                     → lib_id          (NOT library_id)
add_sticker                  → lib_id, scale   (NOT library_id, NOT width)
add_music                    → lib_id          (NOT library_id)
add_sfx                      → lib_id          (NOT library_id)
add_text                     → style, z        (NOT font_size / color / z_index)
add_audio                    → mix             (NOT layer)
add_lower_third              → title, subtitle (no z_index, no name param)
code_snapshot                → lang            (NOT language; no filename param)
code_diff                    → before, after   (NOT old_code / new_code)
terminal_capture             → command, output (NOT text / content / title)
diagram_create               → type            (NOT chart_type)
```

**Text styles**: `branding.title` · `branding.subtitle` · `branding.body` · `branding.code` · `branding.caption`

**Audio mix modes**: `duck_main` · `add` · `replace`

---

## Library IDs

**Cutaways**: `cut_terminal_run` · `cut_code_scroll` · `cut_git_log` · `cut_dashboard` ·
`cut_thinking_pause` · `cut_browser_inspect` · `cut_docker_ps` · `cut_test_run`

**Music**: `mus_lofi_focus` · `mus_upbeat_intro` · `mus_cinematic_build` ·
`mus_corporate_bg` · `mus_outro_calm` · `mus_hacking_techno`

**SFX**: `sfx_success` · `sfx_fail` · `sfx_error_beep` · `sfx_coin` · `sfx_whoosh` ·
`sfx_keyboard` · `sfx_notification` · `sfx_explosion` · `sfx_drum_roll` · `sfx_applause`

**Memes**: `meme_this_is_fine` · `meme_thanos_snap` · `meme_galaxy_brain` ·
`meme_surprised_pikachu` · `meme_works_on_my_machine`

**Stickers**: `stk_loading` · `stk_fire` · `stk_checkmark` · `stk_thinking` ·
`stk_rocket` · `stk_bug` · `stk_thumbs_up` · `stk_coffee`

---

## Render

```
vlog_render(project_id, quality="medium", apply_branding=True)
# apply_branding=False → no intro/outro/watermark
# quality: low | medium | high

vlog_timeline_inspect(project_id)           # review layout before rendering
vlog_preview_frame(project_id, at_seconds=X)  # check one frame as PNG
```

