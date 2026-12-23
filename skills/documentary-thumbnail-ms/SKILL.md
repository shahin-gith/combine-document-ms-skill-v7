---
name: documentary-thumbnail-ms
description: Bangla documentary thumbnails — big emotional face/subject, light bright background, red marking on key detail only, 3–5 word bold Bengali question/accusation. Layer compositing on photoshop-thumbnail-by-ms. Learned from Bangla documentary thumbnail patterns + Shahin's 14 reference photos, 18 Dec 2026. Technique only — never copy a person, face, text, branding or exact layout.
version: 1.3.0
---

# Documentary Thumbnail by MS

## 60-second quick-start
Inputs: documentary topic + one-line promise, exact subject (own/generated/
copyright-free face or object), faded world background (map/archive/place),
page name.
Run: pick formula below → compose by code (PIL, reuse
`photoshop-thumbnail-by-ms/scripts/compose_thumbnail.py` approach) →
view full + 168px → fix → show Shahin → use only after approval.
Gates: exact subject, 168px legibility, no copyrighted image, Shahin approval.

## 1. Purpose & scope
Problem: documentary videos need a 1-second conflict read — suffering/curious
face + accusation — not a pretty poster. Generic thumbnails get no click.
Output: 1280×720 PNG (+168px check); vertical 1080×1920 variant for Reels/Shorts.
In scope: history, mystery, human-story, science, place documentaries (FB/YT).
Out of scope: news cards, logos, in-video graphics, copyrighted posters/photos
(even with credit), real-person AI face of a living person without verified source.

## 2. Fixed vs variable
| Fixed every run | Variable per video |
|---|---|
| One dominant face/subject, 35–55% frame height, right side (or two-face face-off) | Who/what the subject is; expression: suffering/curious/shocked/pointing |
| Red marking ONLY around key object/detail (dish/document/place) or red keyword line/box — NEVER over/behind face (Shahin 18 Dec 14:41) | Which detail is ringed; hero word colour |
| Text left ~50%: 3–5 Bengali words, 2–3 lines, question/accusation, thick dark outline | Exact words; kicker line (era/series) |
| Max 3 text colours on light bg: dark navy/brown neutral / red alarm / yellow hero with dark outline | Line colour order |
| LIGHT bright background mandatory (soft light colours; dark banned unless Shahin asks — 18 Dec 14:41): bright daylight/cream/light archive, light wash for text zone, no heavy dark gradient/vignette | Background scene per topic |
| Two opposing elements where story allows (object vs object, face vs face) | The opposing pair |
| Page pill small corner, never end-card; readable at 168px | Page name/colour |
| Copyright-free/generated/own subject only; text set by code, never by image model | Own frame vs generated realistic vs copyright-free photo |

Conflict with a fixed element → raise with Shahin, never silently drift.

## 3. Steps (each output feeds the next)
1. Promise: one question/accusation in 3–5 words the video truly answers.
   More words = concept wrong, redo. Claim verified before design.
2. Subject: REALISTIC PHOTO mandatory (Shahin, 18 Dec 2026: "রিয়ালিস্টিক ফটো
   ইউজ করো কোন 2D না"). Own frame / generated photorealistic plate /
   copyright-free exact photo only. 2D, cartoon, flat illustration and
   code-drawn subjects are BANNED. Face large, emotion clear, subject right
   35–55%, empty LIGHT space left for text, no text in generated plate.
   No exact subject → generate photorealistic generic of same kind, flag to
   Shahin. Never wrong person/brand, never poster/photo from news/film
   even with credit.
3. Opposing element: second object/face that creates the conflict
   (medicine vs money, past vs present). Skip only if story has none.
4. Background plate: bright/light scene (daylight, cream wall, light archive);
   brighten plate if needed, light wash left for text. Red circle/arrow ONLY
   around the key detail (e.g. petri dish in hand), face fully uncovered.
5. Compose by code: background → red device → subject cut-out (white outline,
   shadow) → opposing element → text lines (Baloo Da 2 / Hind Siliguri Bold,
   stroke+shadow, fit-measured inside left zone) → kicker → page pill →
   vignette+grain.
6. Check: full size AND 168px; headline readable, no tofu (Latin in Latin
   font), face not covered by text, emotion reads in 1 second.
7. Variants if asked: change ONE variable (expression/text/red device).
8. Show Shahin; upload only after approval, AI disclosure where required.

## 4. Do's & don'ts
Do: B/W/desaturated portrait for history; colour close-up for human story;
yellow on hero word; question mark/exclamation as hook; rotate backgrounds.
Don't: dark/heavy-gradient thumbnail (banned 18 Dec 2026 unless Shahin asks);
red circle over/behind face; small distant presenter; many small faces collage; text over busy
photo without outline; >5 words; clickbait the video doesn't deliver;
copyrighted still/poster/news photo; AI-generated Bengali text inside image;
2D/cartoon/code-drawn subject (banned 18 Dec 2026 — realistic photo only).

## 5. No guessing / unknowns
- No copyright-free exact face (e.g. historical figure) → flag to Shahin;
  proposed default: generated photorealistic likeness-free subject (object/place/silhouette photo).
- Accusation unverified → stop, verify/attribute first; thumbnail never
  states as fact what video presents as claim.
- Unknown: which red device pulls best per Page — test variants, check
  weekly analysis, keep what gets views (Shahin rule 17 Dec 2026).


## 5b. Named layout options (Shahin references, 18 Dec 2026)
Pick ONE per video; rotate across a Page so thumbnails don't repeat.
- **face-off:** two large realistic cut-out faces left+right facing centre,
  huge stacked text centre between them, smaller B/W archive faces behind
  centre, white/glow outline + shadow on cut-outs. Podcast variant: big
  microphones foreground bottom corners, small name plate under text.
- **centre-text:** one large subject right (or left), centre stacked text
  2–4 lines, colour per line (white/yellow hero/red/green), hero word
  biggest, tight line height; subject may overlap text edge, face never covered.
- **pinned-archive:** B/W old photos, white border, rotated, red/orange
  push-pins on light parchment/map; optional red investigation string
  connecting pins; text right/centre, one line red.
- **torn-split:** jagged torn-paper edge splits old/new or B/W/colour of
  same place/person; text on the colour side or across the tear.
- **brush-banner:** red/white brush-stroke banner or black/red/yellow
  stacked word-boxes (slight rotation) behind text lines so text reads
  on busy/saturated backgrounds; torn white strip for sub-line.
Colour: saturated light field (yellow/green/blue/red) allowed and often
better than photo bg; B/W/desaturated archive element against colour
field is the signature contrast. Still light/bright default — saturated
≠ dark/muddy; dark banned unless Shahin asks.
Red devices: circle around key detail OR one person in a crowd
(identifying, face uncovered), red keyword box/banner, red eye-band
only on a villain/accused figure where story justifies it.
Accents: max ONE — views badge, emoji, arrow to key object, floating icon.
Hierarchy test: face + hero word must read at 168px; rest is texture.

## 6. Vertical variant (1080×1920)
Top→bottom: page pill top-centre → kicker → headline 2 lines huge →
subject large centre, red circle on key detail only → opposing element/badge
bottom-centre. Keep face+text in centre safe zone. Check at 168px wide.

## 7. Template & checklist
Prompt template: "Documentary thumbnail, [topic]: subject [face/object,
emotion] right on LIGHT bright background, red circle around [key detail]
only (never face), opposing [element], left text '[3–5 word question]'
dark navy/red lines, page pill '[page]' corner, 1280×720, readable at 168px."
Checklist: ☐ 3–5 words, verified promise ☐ big emotional exact subject,
copyright-free ☐ red on key detail only, face uncovered ☐ ≤3 text colours, no tofu ☐ LIGHT bright background (not dark) ☐ 168px readable ☐ shown to Shahin, approved.

Example v3 (centre-text + brush-banner + pinned B/W archive, saturated yellow field, red circle on dish): `~/workspace/your_files/documentary-thumb-realistic1-v3.png` (18 Dec 2026).
Example v2 (light, red on dish): `~/workspace/your_files/documentary-thumb-realistic1-v2.png`
(18 Dec 2026, Shahin correction). Earlier dark realistic{1,2,3} superseded on
brightness/red placement. Reference set: 24 thumbnails, contact-sheet{,2}.jpg.
Old examples: `~/workspace/your_files/documentary-thumb-realistic{1,2,3}.png`
(penicillin scientist+petri dish, Sundarbans tiger in mangrove, Dhaka bus
driver in jam — generated photorealistic plates, red circle, Baloo Da 2 Bold
with RAQM shaping, 18 Dec 2026). Old drawn example{1,2,3} superseded.
Analysis: `~/workspace/skill-reference-analysis/documentary-thumbnail-2026-12-18/ANALYSIS.md`.

## Shahin-selected styles (18 Dec 2026 15:02 SGT)
1. Brush-banner yellow field (documentary-thumb-realistic1-v3.png) — main style
2. Pinned-archive parchment (documentary-thumb-style-pinned.png)
3. Centre-text saturated field, big subject right (documentary-thumb-more1.png, Sundarbans)
Use these three first for documentary thumbnails; other layouts only if topic needs.
