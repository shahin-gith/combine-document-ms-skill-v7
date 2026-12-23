---
name: subtitle-style-ms
description: Subtitle Style by MS — integrated phrase subtitles for dark motion graphics: short white Bengali phrase top-centre or below the card (optional blue underline wipe), or blue/coral accent pill attached to card/hero word; blur-to-sharp rise-in, clause-length chunks, voice-measured sync, no bottom caption bar and no word-by-word highlight. Learned from a reference (18 Dec 2026); technique only.
---

# Subtitle Style by MS

## Quick start
- Inputs: approved script, recorded voiceover, measured timings (ffmpeg silencedetect or Faster-Whisper), scene map from visual-motion-ms.
- Run order: voice → measure timings → chunk script into clauses → assign each chunk a placement → render with motion → frame-check → show Shahin → upload only after permission.

## 1. Purpose & scope
- Problem: bottom caption bars cover visuals and look generic; word-by-word karaoke fights this calm premium motion style.
- Output: subtitles that feel part of the composition and land exactly on the spoken clause.
- In scope: chunking, placement, type size/weight/colour, pill/underline, in/out animation, sync.
- Out of scope: script wording/facts, voice, visual elements (visual-motion-ms), platform caption files unless Shahin asks.

## 2. Fixed vs. variable
| Fixed every run | Variable per video |
|---|---|
| One phrase at a time, ~3–6 Bengali words (one clause) | Exact chunk boundaries from script |
| No bottom caption bar; no current-word colour highlight | Placement per scene (top / below-card / pill) |
| White medium-weight Bengali sans, ~3.5–4.5% of frame height (36–48 px @1080p) | Hero word text/size 120–200 px @1080p |
| Placements: top-centre ~10–16% from top; below-card ~72–80%; or accent pill on card edge/beside hero | Pill colour blue vs coral |
| Enter: fade + rise 10–20 px + blur→sharp, 0.3–0.45 s ease-out; exit fade/blur as next replaces it in same anchor | Underline wipe on/off per phrase |
| Appears on first spoken word; timing measured from actual voice | Hold time = spoken clause (~1.5–3 s) |
| Pill text measured to fit inside pill with ≥24 px horizontal padding @1080p | Language (Bengali default; Latin words in Latin font) |

Conflicts with a fixed element: raise with Shahin, never silently drift.

## 3. Repeatable steps
1. Chunk script into clauses of 3–6 words; a chunk never splits a name/number from its unit.
2. Measure each chunk's start/end from the voice (silencedetect segments, refine with Whisper if available). Never guess timings.
3. Assign placement: top-centre when card fills centre; below-card when card is upper/centre and space below is free; pill for the key takeaway/keyword of a beat (max 1 pill per beat).
4. Typeset: measure text width; shrink font until it fits its zone/pill with padding; Bengali font for Bengali, Latin font for English words (Bengali fonts tofu Latin).
5. Animate in (fade+rise+blur→sharp 0.3–0.45 s), optional blue underline wipes L→R under below-card phrases across the clause; animate out 0.25 s before/with next chunk.
6. Sync check: play with voice; phrase must land on its first word and the named visual builds simultaneously.
7. Frame-check contact sheet: no text outside pill/frame, no overlap with card, readable at phone size. Fix only broken frames; versioned filename.

## 4. Do's & don'ts
- Do: keep anchor position consistent within a scene; emphasis via hero word/pill, not colouring single words.
- Do: keep phrases short enough to read in their hold time.
- Don't: bottom black caption bar, karaoke word highlight, two phrases at once, guessed timings, text touching pill edges.
- Don't: copy reference wording/branding; subtitles carry only our approved script.

## 5. Unknowns / no guessing
- Reference font unknown → default Hind Siliguri Medium/SemiBold or Noto Sans Bengali. One question to Shahin if he wants a different font, with this default proposed.
- Vertical placement untested → default: top-centre 8–12%, below-card 78–84%. Ask before first vertical use.

## 6. Prompt template
"Subtitle this video with subtitle-style-ms: clause chunks of 3–6 Bengali words, white medium text top-centre / below-card / blue-or-coral pill per scene, blur-to-sharp rise-in, timings measured from the voiceover, no bottom bar, no word highlight. Script: [approved script]. Frame-check before showing me; do not upload without permission."

## Checklist
- [ ] Chunks 3–6 words, one at a time
- [ ] Timings measured from voice, land on first word
- [ ] Placement per scene, consistent anchor
- [ ] Text fits pill/zone with padding, no tofu
- [ ] Blur→sharp rise-in, clean exit
- [ ] Frame-checked, shown before upload
