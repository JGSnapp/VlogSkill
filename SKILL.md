---
name: vlog-mcp
description: >
  How to create AI-generated videos using the VlogMCP MCP server. Use this skill
  whenever the user wants to create a video, devlog, screencast, incident report,
  demo recording, or any video content. Also use it for: generating TTS narration,
  adding code snapshots to videos, creating timelines, rendering MP4 files, or
  publishing to Telegram. Trigger on keywords: vlog, видео, запись, TTS, нарратор,
  таймлайн, рендер, mp4, screencast, devlog, публикация в телеграм.
---

# VlogMCP Skill

## Workflow (always follow this order)

```
1. vlog_project_create       → get project_id
2. Generate assets           → TTS, code snapshots, diagrams, screenshots
3. vlog_timeline_create      → set total duration
4. Add backgrounds           → color bg, cutaway clips, image bg
5. Add overlays              → text, images, code blocks, lower thirds, memes
6. Add audio                 → voice narration, music, sfx
7. vlog_preview_frame        → check a frame visually
8. vlog_render               → produce final MP4
9. vlog_publish              → optional, send to Telegram
```

Always pass the `project_id` returned by `vlog_project_create` to every subsequent call.

---

## Critical field names

Every one of these has been confirmed by testing. Wrong names cause `Extra inputs are not permitted`:

```
add_color_bg / add_image_bg  → duration    (NOT end)
add_cutaway                  → id          (NOT library_id)
add_meme                     → lib_id      (NOT library_id)
add_sticker                  → lib_id      (NOT library_id), scale (NOT width)
add_music                    → lib_id      (NOT library_id)
add_sfx                      → lib_id      (NOT library_id)
add_text                     → style       (NOT font_size / color)
add_audio                    → mix         (NOT layer)
code_snapshot                → lang        (NOT language)
diagram_create               → type        (NOT chart_type)
```

**Text styles**: `branding.title` · `branding.subtitle` · `branding.body` · `branding.code` · `branding.caption`

**Audio mix modes**: `duck_main` (lowers music under voice) · `add` · `replace`

---

## Effects

All overlay objects support fade in/out:
```json
"appear":    {"effect": "fade", "duration": 0.4}
"disappear": {"effect": "fade", "duration": 0.4}
```
Instant cut (default): `{"effect": "none"}` or omit entirely.

---

## Asset generation

```
vlog_tts_generate       → MP3 narration
  voice: alloy | echo | fable | onyx | nova | shimmer | coral | sage | ash | ballad | verse
  model: gpt-4o-mini-tts (new voices) | tts-1 (classic)
  instructions: voice style prompt (gpt-4o-mini-tts only)

vlog_code_snapshot      → PNG of syntax-highlighted code (Monokai), param: lang
vlog_code_diff          → PNG of unified diff (red/green)
vlog_terminal_capture   → PNG of terminal output
vlog_diagram_create     → PNG chart, param: type = bar_chart | pie | table
vlog_screenshot_take    → PNG screenshot of current screen
vlog_image_generate     → AI-generated image (openai | stability)
vlog_asset_trim         → trim audio/video + fade, fade_type: linear | exponential
```

---

## Timeline: backgrounds

One background per time segment (they tile the video end-to-end):

```
vlog_timeline_add_color_bg(project_id, color="#1a1a2e", start=0, duration=10)

vlog_timeline_add_cutaway(project_id, source="library", id="cut_code_scroll",
                          start=10, duration=11)

vlog_timeline_add_image_bg(project_id, asset_id="...", start=21, duration=5)
```

---

## Timeline: overlays

```
vlog_timeline_add_text(project_id, text="Hello", style="branding.title",
                       x="center", y="center", z=1, start=0, duration=5)
# x/y accept: int pixels | "center" | "right-N" | "bottom-N"

vlog_timeline_add_code_block(project_id, asset_id="...", start=0, duration=8, z=2)

vlog_timeline_add_lower_third(project_id, title="Author", subtitle="Role",
                              start=0, duration=4, z=10)

vlog_timeline_add_plate(project_id, plate="section_card", text="Chapter 1",
                        start=0, duration=4, z=5)
# plate: section_card | quote_card | fact_card | cta_card

vlog_timeline_add_meme(project_id, lib_id="meme_this_is_fine",
                       x=800, y=400, width=300, start=5, duration=4, z=3)

vlog_timeline_add_sticker(project_id, lib_id="stk_rocket",
                          x=100, y=100, scale=150, start=0, z=4)
# duration auto-detected from GIF if omitted
```

---

## Timeline: audio

```
vlog_timeline_add_audio(project_id, asset_id="ast_...", start=0.5,
                        volume=1.0, mix="duck_main")

vlog_timeline_add_music(project_id, lib_id="mus_lofi_focus",
                        start=0, volume=0.15)

vlog_timeline_add_sfx(project_id, lib_id="sfx_success", start=4.8)
```

---

## Library IDs

**Cutaway videos**: `cut_terminal_run` · `cut_code_scroll` · `cut_git_log` ·
`cut_dashboard` · `cut_thinking_pause` · `cut_browser_inspect` · `cut_docker_ps` ·
`cut_test_run`

**Music**: `mus_lofi_focus` · `mus_upbeat_intro` · `mus_cinematic_build` ·
`mus_corporate_bg` · `mus_outro_calm` · `mus_hacking_techno`

**SFX**: `sfx_success` · `sfx_fail` · `sfx_error_beep` · `sfx_coin` ·
`sfx_whoosh` · `sfx_keyboard` · `sfx_notification` · `sfx_explosion` ·
`sfx_drum_roll` · `sfx_applause`

**Memes**: `meme_this_is_fine` · `meme_thanos_snap` · `meme_galaxy_brain` ·
`meme_surprised_pikachu` · `meme_two_buttons` · `meme_distracted_boyfriend` ·
`meme_chad_vs_virgin` · `meme_ancient_aliens` · `meme_typing_speed` ·
`meme_works_on_my_machine`

**Stickers**: `stk_loading` · `stk_fire` · `stk_checkmark` · `stk_thinking` ·
`stk_rocket` · `stk_bug` · `stk_thumbs_up` · `stk_coffee`

Use `vlog_library_search("query")` to find items by keyword.

---

## Render and inspect

```
vlog_render(project_id, quality="medium", apply_branding=True)
# apply_branding=False → skips intro clip, outro clip, watermark
# quality: low | medium | high

vlog_timeline_inspect(project_id)          # human-readable timeline layout
vlog_preview_frame(project_id, at_seconds=5.0)  # renders one frame as PNG
vlog_asset_list(project_id)                # all assets in project
```

---

## Known issues

- **`vlog_timeline_add_progress_bar`** — rendering fails with ffmpeg error `Undefined constant 'H'`. **Workaround**: remove with `vlog_timeline_remove` before rendering, or replace with a `branding.caption` text overlay showing step (e.g. `[ 2 / 4 ]`).
