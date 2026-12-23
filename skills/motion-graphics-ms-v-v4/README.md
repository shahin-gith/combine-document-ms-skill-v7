# Motion Graphics MS V V4 (Vertical)

A reusable AI-agent skill for Bengali vertical data/tech explainer Reels
(90–130s) with a fixed cartoon presenter in the bottom-right corner changing
poses per beat, alternating dark-navy and cream scenes, kinetic top subtitle,
centre diagram/product/map visuals, hero numbers counting up,
price/comparison cards, red/green/blue verdict badges, and an honest
reality-check ending with a comment CTA.

## What it produces

- 90–130s vertical video (1080×1920, 30fps) answering one sharp question
- Bengali script + storyboard table (poses and badges listed)
- Cover frame, caption with source and hashtags, AI-label plan

## How to use

1. Copy this folder into your agent's skills directory
   (the folder containing `SKILL.md` is the skill).
2. Ask your agent, for example:

   > Use the motion-graphics-ms-v-v4 skill. Question: [X কেন চলছে না?]
   > Verified facts: [numbers + sources]. Show me the fact sheet, script
   > and storyboard first. Do not render until I approve.

3. Follow the approval gates in `SKILL.md`: verify facts → script →
   storyboard/elements → video → upload package.

## Structure

- `SKILL.md` — the skill (purpose, fixed vs variable, blueprint, guardrails,
  template, checklist)
- `examples/` — 20s example video, frames, storyboard
- `references/skill-creation-standard.md` — the six-point standard this
  skill was written to

## Licence

MIT — free to use. See `LICENSE`. Free to use, copy, modify and distribute;
keep the copyright notice.
