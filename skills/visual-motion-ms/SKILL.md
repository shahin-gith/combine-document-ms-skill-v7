---
name: visual-motion-ms
description: Visual Motion by MS — dark glass-card motion graphics: ambient glow + faint grid, blur-to-sharp staggered entrances, slow push-in, expanding-circle transitions, hero word, bar/line/ring draws, cursor clicks. Use when Shahin asks for this visual motion style on a video. Technique learned from a reference (18 Dec 2026); never copy reference content/footage/branding.
---

# Visual Motion by MS

## Quick start
- Inputs: approved script with per-line timings measured from the actual voiceover, list of visual elements per line, orientation (reference is 1920×1080 horizontal; adapt proportionally if Shahin chooses vertical).
- Run order: script approved → voice recorded → timings measured (silencedetect/Whisper) → scene/element map → render → frame-check contact sheet → show Shahin → upload only after permission.
- Companion: pair with `subtitle-style-ms` for captions in this style.

## 1. Purpose & scope
- Problem: flat, static or pop-in motion graphics look cheap and lose viewers.
- Output: smooth, premium dark motion-graphics scenes where every element builds in sync with the spoken keyword.
- In scope: background, cards, icons, hero words, bars, transitions, cursor, camera move.
- Out of scope: script facts, voice choice, subtitle wording (see subtitle-style-ms), thumbnails, uploading.

## 2. Fixed vs. variable
| Fixed every run | Variable per video |
|---|---|
| Dark background (navy ~#0A112B or warm brown-black ~#240F0E) + faint grid + slow drifting glow | Which of the two background hues per scene; accent blue vs coral |
| Blur→sharp + fade + slight rise/scale entrances, 0.35–0.6 s ease-out | Which elements appear |
| Sibling stagger 0.2–0.3 s left→right, synced to naming word | Element count/order from script |
| Slow push-in ~100%→103–105% per scene | Scene length 4–8 s |
| Glass centre card, rounded 16–24 px @1080p, thin light border | Card contents (mockup, chips, list, diagram) |
| Expanding-circle wipe (0.5–0.8 s) or blur-crossfade/card-morph between beats; no hard cuts | Transition anchor point |
| New element every 1.5–3 s on a spoken keyword | Hero word text |
| Text measured to fit inside its box/pill with padding | Language/topic/assets (copyright-free/original only) |

Conflicts with a fixed element: raise with Shahin, never silently drift.

## 3. Repeatable steps
1. Split script into beats (4–8 s); assign each beat one card/hero/diagram and its elements in naming order.
2. Measure voice timings; write element cue times = spoken keyword times.
3. Build background layer: dark fill, faint grid (alpha ~8–12%), 2–3 radial glow blobs drifting slowly (parallax, different speeds).
4. Per scene: card enters (scale 0.96→1, fade, blur→sharp, 0.5 s), then contents stagger in; bars wipe L→R 0.8–1.2 s; lines draw from centre; rings expand+fade for reveals.
5. Hero beats: huge bold word, letters stagger blur→sharp 0.06–0.1 s apart; side chips slide in after.
6. UI-action beats: cursor glides (ease-in-out) to target, click = target scale pulse 1→0.96→1.
7. Transition beats with expanding circle of next background colour from centre, 0.5–0.8 s ease-in-out, or blur crossfade.
8. Apply slow push-in to whole scene; render 30 fps; loudness-normalize voice-led mix (~−16 LUFS, TP −1.5).
9. Frame-check contact sheet (fps=1/2 tile): no tofu, no text outside boxes, no binary pop-ins, subject matches script. Fix only broken frames; new versioned filename.

## 4. Do's & don'ts
- Do: ease everything; keep background moving subtly; sync every entrance to a spoken word; keep one focal element at a time.
- Do: normal speed always — slow drift is ambient only, entrances are brisk.
- Don't: hard cuts between beats, binary pop-in, fast zoom/shake, static frozen background, more than one hero word per beat.
- Don't: copy any reference video's content, logos, footage or music; use original/copyright-free assets only, exact subject match.

## 5. Unknowns / no guessing
- Reference font/easing exact values unknown → default: Hind Siliguri/Noto Sans Bengali, ease-out cubic. Flag if Shahin wants otherwise (one question + this default).
- Vertical adaptation untested → default: same proportions scaled, card 88% width. Ask before first vertical use.

## 6. Prompt template
"Make a [duration] [orientation] video on [topic] using visual-motion-ms: dark [navy/brown] grid+glow background, glass cards, blur-to-sharp staggered entrances synced to the voiceover keywords, slow push-in, expanding-circle transitions, hero word [word]. Script: [approved script]. Voice timings measured, not guessed. Frame-check before showing me; do not upload without permission."

## Checklist
- [ ] Timings measured from actual voice
- [ ] Every entrance blur→sharp, eased, staggered
- [ ] Background glow drifting, grid faint
- [ ] Circle-wipe/blur transitions, no hard cuts
- [ ] Text fits inside boxes, frame-checked
- [ ] Shown to Shahin before any upload
