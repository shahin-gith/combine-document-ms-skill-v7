# Motion Graphics MS V V1 (Vertical)

A reusable AI-agent skill for Bengali vertical explainer videos in a soft
pastel, chaptered diagram style: one idea per scene, a big Bengali headline,
a flat diagram that builds step by step with the voiceover, and a
keyword-highlighted subtitle pill.


## What it produces

- 2–5 minute vertical video (1080×1920, 30fps), 6–8 chapters
  (a 20–30s sample uses 3 chapters with the same layout rules)
- Chaptered Bengali script + scene storyboard table
- Thumbnail, caption with source and hashtags, AI-label plan

## How to use

1. Copy this folder into your agent's skills directory
   (the folder containing `SKILL.md` is the skill).
2. Ask your agent, for example:

   > Use the motion-graphics-by-ms skill. Topic: [বিষয়] |
   > Channel: [channel] | Length: [৩ মিনিট] |
   > Audience: [সাধারণ বাংলাদেশি দর্শক]. Show me the spine, chapters,
   > script and storyboard first. Do not render until I approve.

3. Follow the approval gates in `SKILL.md`: topic → script → elements →
   video → upload package.

## Structure

- `SKILL.md` — the skill itself: purpose/scope, fixed vs. variable
  elements, core style, step-by-step blueprint, do's & don'ts,
  no-guessing rules, prompt template and checklist.
- `examples/` — a 20-second example video (mobile battery drain) and a
  frame from it. See `examples/storyboard.md` for its script and scenes.
- `references/skill-creation-standard.md` — the six-point standard this
  skill was audited against.
- `CHANGELOG.md` — version history.

## Rules baked in

- Verify every fact, number and date; never invent claims.
- Money claims are reality-checked inside the same video.
- Technique only — never copy a reference video's script, artwork,
  voice or branding. All assets are original or copyright-free.
- Soft light colours, exact-subject visuals, music well below the voice
  (no music at all in Islamic videos).
- Unclear inputs are flagged for clarification instead of guessed.

## Licence

MIT — free to use, copy, modify and distribute. See `LICENSE`.
