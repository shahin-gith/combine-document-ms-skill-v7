---
name: motion-graphics-ms-v7
description: Motion Graphics MS V7 — big-text animation (kicker/headline accent/subtitle pill) with a DIFFERENT visual every scene — collage, ring, app window, mindmap, checklist. Use for tool/feature/list explainers.
---

# Motion Graphics MS V7

## Quick start
Inputs: topic, verified facts, Bengali script, voice. Output: 1920×1080 horizontal motion-graphics video. Gates: topic → script approval → example/elements → render → show → upload only with permission.

## Purpose & scope
Clean SaaS-style explainer: cream notebook background, one white UI card centre, headline with orange accent, contents build in sync with voice. In scope: tool features, lists, how-to, comparisons. Out: presenter, stock footage, dark cinematic, vertical (ask first).

## Fixed vs variable
| Fixed | Variable |
|---|---|
| Cream lined bg, margin line, orange progress bottom | Topic, headline words |
| Kicker top-centre, headline black+orange accent | Card contents (chips/bars/ring/calendar) |
| White rounded card, soft shadow, green badge overlap | Badge word, accent colour per channel |
| Bottom white subtitle pill, accent word | Script, voice, music |
| **BIG TEXT minimums @1080p: kicker ≥40px, headline ≥88px, card title ≥44px, chip ≥38px, subtitle ≥48px** (reference was ~30/66/34/24/36 — Shahin 18 Dec 2026: too small, ours ~1.3×) | Scene count |
| Fade+rise/scale ease-out, stagger 0.25s, element every 1.5–3s | |
| Text measured, inside box with padding | |

## Steps
1. Verify facts; script hook ≤10s, one idea per scene 6–10s.
2. Voice first; measure timing (silencedetect), scene/subtitle times from voice.
3. Build scenes: kicker → headline → card rises → chips/bars stagger on naming word → badge pop → subtitle pill per clause.
4. Optional dark-green CTA end scene, lime accent.
5. Music soft under voice, loudnorm I=-16 TP=-1.5. Frame-check sheet; fix tofu/overlap/out-of-box; new filename per version.

## Do / Don't
Do: big readable text, one accent word, white space, smooth easing, Bengali font with correct shaping, Latin in Latin font.
Don't: small text, pop-in, hard cuts, presenter, copyrighted UI screenshots/branding copied, unverified feature/price claims, text outside box.

## Unknowns
Exact reference font/easing unknown — defaults Baloo Da 2 / Noto Sans Bengali, ease-out cubic. Vertical adaptation untested, ask Shahin first.

## Prompt template
"Motion Graphics MS V7 দিয়ে [topic] নিয়ে [duration]s horizontal video বানাও। Cream notebook bg, বড় headline (≥88px, orange accent), centre white UI card, chips stagger, subtitle pill ≥48px, voice-sync timing, frame-check করে দেখাও।"

## Checklist
- [ ] Text sizes ≥ minimums, inside boxes, no tofu
- [ ] Card builds step-by-step on naming words
- [ ] Subtitle synced to measured voice
- [ ] Smooth motion, progress bar, badge
- [ ] Example/frame-check shown before upload

## v1.1.0 — Visual variety rule (Shahin 18 Dec 2026 15:50 SGT)
Text animation copied from first reference only (kicker, headline+orange accent fade+rise, subtitle pill, progress bar, BIG text minimums stay). Visuals inspired by 3 later references; **BAN: same white card/visual repeating scene after scene.** Every scene a different visual type, chosen to match the spoken idea:
- Tilted card/document collage wall; glowing % ring/gauge counting up; keycap/object + waveform; spectrogram/heatmap; comparison cards
- Editor timeline UI; numbered step cards; app-window mockups (prompt/folders/file list/tool list — each different); brand swatches; file tree
- 3D paper stack; highlighted document + price tag; chat-UI frame; mindmap; flowchart; question cards; comic panels; strikethrough hero text; magnifier document; icon checklist cards; giant number
Background may flip light↔dark for a scene (e.g. dark mode) — variety is required, repetition is a defect. Frame-check must show visibly different visuals per scene.
