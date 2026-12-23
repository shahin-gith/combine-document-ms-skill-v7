# Motion Graphics MS V V3 (Vertical)

A reusable AI-agent skill for Bengali vertical AI-tool / new-feature launch
Reels in a fixed 3D-bubble style: pale-blue bubble background, top series
pill, small context line, big blue headline, one centre mockup at a time
(laptop/phone, use-case icon orbit, task list, speed bars, UI toggle demo),
and three-word subtitle chunks with the spoken word highlighted yellow.

## What it produces

- 45–75s vertical video (1080×1920, 30fps), single tool/feature
- Bengali script + scene storyboard table
- Cover frame, caption with source and hashtags, AI-label plan

## How to use

1. Copy this folder into your agent's skills directory
   (the folder containing `SKILL.md` is the skill).
2. Ask your agent, for example:

   > Use the motion-graphics-ms-v-v3 skill. Tool/feature: [name] by [maker].
   > Series: Day [N] of 30. Use-cases: [3–4]. Show me the fact sheet,
   > script and storyboard first. Do not render until I approve.

3. Follow the approval gates in `SKILL.md`: verify facts → script →
   storyboard/elements → video → upload package.

## Structure

- `SKILL.md` — the skill (purpose, fixed vs variable, blueprint, guardrails,
  template, checklist)
- `examples/` — 20s example video, frames, storyboard
- `references/skill-creation-standard.md` — the six-point standard this
  skill was written to

## Licence

MIT — see `LICENSE`. Free to use, copy, modify and distribute; keep the
copyright notice.
