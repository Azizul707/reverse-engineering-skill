# Reverse Engineering Skill

Turn a reference edit you love into your own reusable video editor.

Give it 1–3 reference videos and a name. It measures the style
frame by frame, verifies it with contact sheets, writes a measured
study, builds the editor, tests it on your own recording, grades
it with a scorecard, and refines it with your feedback.

Built from Jad M.H's "How To Steal Any Editing Style With AI
(Properly)" (https://youtu.be/23jiBtv5Uuo) and Joseph's
Figma-breakdown method. Stack: Antigravity (Gemini) + Hyperframes
+ FFmpeg. No Claude Code needed. No paid tool needed.

## The one rule

Learn the **edit**, not the **content**. Never take the reference's
footage, face, voice, music, logo, or words. Take only: timing,
pacing, structure, colours, text style, transitions, and how the
sound behaves.

## The 7 steps

1. **Input** — 1–3 reference videos (link or local file) + a name
   for the new style.
2. **Measure** — every cut, shot length, zoom, flash, fade,
   caption, colour, loudness and music drop, with FFmpeg.
3. **Verify** — contact sheets (2 frames before, 3 after every
   cut); the agent inspects them before any number is recorded.
4. **Study** — a written style study; every claim carries a
   measurement or an exact timestamp.
5. **Build** — the editor, starting from the closest editor
   already built; Hyperframes composition included.
6. **Test + grade** — render your own recording in the new style,
   measure it the same way, score it out of 30. Pass bar: 20+.
7. **Refine** — your feedback becomes a dated rule in the editor,
   so it improves every time it is used.

## Requirements

- **FFmpeg** — for measuring (scene cuts, loudness, frames).
- **Node.js 22+** — for Hyperframes rendering.
- No account, no paid tool, no cloud.

## Install

### Antigravity

```bash
git clone https://github.com/<your-username>/reverse-engineering-skill.git
cp -r reverse-engineering-skill <your-project>/.agents/skills/reverse-engineering
```

Or tell your Antigravity agent:

> Install the skill from https://github.com/<your-username>/reverse-engineering-skill
> — clone it and copy the skill folder into `.agents/skills/reverse-engineering/`.

### Claude Code

```bash
cp -r reverse-engineering-skill ~/.claude/skills/reverse-engineering
```

## Usage

In Antigravity (or Claude Code), say:

> Reverse-engineer this edit style for me: [link to the reference
> video]. Call the style "Cursor calm style". My video is a 60-second
> SaaS explainer, 16:9, for my own product.

The agent measures the reference, writes the study
(`studies/<style-name>-study.md`), builds the editor
(`editors/<style-name>/EDITOR.md`), tests it on your recording,
and shows you the render with its scorecard.

## What it cannot do

- It measures a **style**. It cannot download or reuse the
  reference's footage, voice, music, or words — and it must not.
- Caption OCR and face detection on Windows need Tesseract or
  manual reading (no Apple text/face reader).
- The full pipeline in Antigravity (Gemini) is not verified to
  match Claude Code frame-for-frame; the measuring (FFmpeg) and
  the rendering (Hyperframes) are tool-based and transfer, the
  model's judgement does not automatically transfer.
- A first render is never the final render. The scorecard and
  your review gate apply every time. Never promise a one-shot
  edit.

## File layout

```
reverse-engineering-skill/
  SKILL.md     # the skill (this is the whole skill)
  README.md    # this file
```

## Credits

- Jad M.H — "How To Steal Any Editing Style With AI (Properly)",
  https://youtu.be/23jiBtv5Uuo
- Joseph — "How to Edit VIRAL Talking Head Videos Using Fable 5.2!",
  https://youtu.be/lnF3TUIWkO4
