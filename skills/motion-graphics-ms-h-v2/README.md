# Motion Graphics MS H V2 (Horizontal)

A reusable AI-agent skill for Bengali horizontal explainer/listicle
videos in a kinetic-typography card style: words build word-by-word on
the left exactly as they are spoken (keyword in a coral highlight box),
while the right side shows UI mockup, chart and logo cards. Dark-brown,
cream and coral backgrounds rotate by scene type, and numbered chapter
cards with a film-strip motif reset each section.


## What it produces

- 2–13 minute horizontal video (1920×1080, 30fps), 5–10 chapters
- Chaptered Bengali script + scene storyboard table
- Thumbnail, caption with source and hashtags, AI-label plan

## How to use

1. Copy this folder into your agent's skills directory
   (the folder containing `SKILL.md` is the skill).
2. Ask your agent, for example:

   > Use the motion-graphics-ms-h-v2 skill. Topic: [বিষয়] |
   > Channel: [channel] | Length: [মিনিট] | Chapters: [সংখ্যা] |
   > Audience: [দর্শক]. Show me the spine, chapter list, script and
   > storyboard first. Do not render until I approve.

3. Follow the approval gates in `SKILL.md`: topic → script → elements →
   video → upload package.

## Structure

- `SKILL.md` — the skill itself: purpose/scope, fixed vs. variable
  elements, core style, step-by-step blueprint, do's & don'ts,
  no-guessing rules, prompt template and checklist.
- `examples/` — a 20-second example video (3 battery-saving settings)
  and a frame from it. See `examples/storyboard.md`.
- `references/skill-creation-standard.md` — the six-point standard this
  skill was audited against.
- `CHANGELOG.md` — version history.

## Rules baked in

- Verify every statistic; name the source on screen.
- Money claims are reality-checked inside the same video.
- Technique only — never copy a reference video's script, artwork,
  voice or branding. All assets are original or copyright-free.
- A new visual element every 1.5–3 seconds, synced to the spoken word.
- Unclear inputs are flagged for clarification instead of guessed.

## Licence

MIT — free to use, copy, modify and distribute. See `LICENSE`.
