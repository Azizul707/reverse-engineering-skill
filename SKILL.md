---
name: reverse-engineering
description: Turn a reference edit you love into your own reusable video editor. Give 1-3 reference videos and a style name; the skill measures the style frame by frame with FFmpeg, verifies it with contact sheets, writes a measured study, builds a Hyperframes editor, tests it on your own recording, and grades it with a scorecard. Use when a client shows a style they want copied, or when you want to steal an edit style properly — timing, pacing, structure, colours, captions and sound, never the footage, voice, music or words.
---

# Reverse Engineering Skill — Antigravity

Turn a reference edit you love into your own reusable editor.
You give 1–3 reference videos and a name. The skill measures the
style, writes a study, builds the editor, tests it on your own
recording, grades it, and refines it with your feedback.

Built from: Jad M.H, "How To Steal Any Editing Style With AI
(Properly)", https://youtu.be/23jiBtv5Uuo (Video 16 in the
learning notes) + Joseph's Figma-breakdown method (Video 15).
Stack: Antigravity (Gemini) + Hyperframes + FFmpeg. No Claude
Code needed. No paid tool needed.

## 0. The one rule (never break it)

Learn the EDIT, not the content. Never take the reference's
footage, face, voice, music, logo, or words. Take only: timing,
pacing, structure, colours, text style, transitions, and how the
sound behaves. The new video is always your own video — your
footage, your script, your voice.

## 1. Inputs (what the owner gives you)

- 1–3 reference videos: YouTube / Instagram / TikTok links, or
  local files. (Download them first if they are links — the
  owner downloads on their own PC; yt-dlp does not work in this
  VM.)
- A name for the new style, e.g. "Cursor calm style".
- What the new video is for (whose footage, whose script, what
  length, what aspect ratio).

If any input is missing, ask for it. Never guess a reference.

## 2. Measure everything (local tools, free)

Work on a COPY of the reference. Never edit the original file.
Measure with FFmpeg. Every number below goes into the study
with its timestamp.

### 2a. Basic facts
```
ffprobe -v quiet -show_entries format=duration,size \
  -show_entries stream=codec_type,width,height,r_frame_rate,nb_frames \
  -of default=noprint_wrappers=1 <reference.mp4>
```
Record: duration, resolution, fps, total frames, file size.

### 2b. Cuts — where they are and what kind
```
ffmpeg -v info -i <reference.mp4> -vf "scdet=t=5" -f null - 2>&1 \
  | grep "lavfi.scd"
```
Each hit prints `lavfi.scd.score` and `lavfi.scd.time` — the cut
timestamp. Start with t=5. If cuts are missed, lower it (t=3);
if there are false hits, raise it (t=10). Dark or minimal
videos score low: mostly-black frames change little between
shots, so a hard cut can score under 10.
VERIFIED on the v1 portfolio render (60s, mostly black): scdet
t=10 missed the 10s/30s/40s/50s cuts; scdet t=5 found them all
— 10s (9.6), 20s (11.1), 30s (9.3), 36.7s (12.8), 40s (7.8),
50s (6.7). The 36.7s hit is an internal cut inside a scene.
Do NOT use the `select='gt(scene,...)'` approach — on this same
file it selected 0 frames.
Record every cut timestamp. Then classify each cut by looking
at the frames (step 3): new shot, jump cut, punch-in (and how
far it zooms), flash, fade, black screen, whip. A flash can
count as two cuts; a fast whip counts as one — never trust the
number alone.

Also record: shot count, average shot length, longest shot,
shortest shot.

### 2c. Frames — contact sheets
```
ffmpeg -i <reference.mp4> -vf "fps=1,scale=320:-1,tile=4x5" contact.jpg
ffmpeg -ss <CUT_TIME> -i <reference.mp4> -frames:v 1 cut_<NN>.jpg
```
For every cut: save 2 frames BEFORE and 3 frames AFTER the cut.
Look at them (step 3) before writing any number down.

### 2d. Sound — loudness, drops, effects
```
ffmpeg -i <reference.mp4> -af loudnorm=print_format=json -f null - 2>&1
ffmpeg -i <reference.mp4> -vn -af volumedetect -f null /dev/null 2>&1
ffmpeg -i <reference.mp4> -af "silencedetect=noise=-40dB:d=0.3" \
  -vn -sn -dn -f null - 2>&1 | grep silence_
```
Record: integrated loudness (LUFS), mean volume, max volume,
where the music drops out, where the silence gaps are, and
where the clicks / whooshes / booms land (by ear + by the
level jumps). Note which cuts land on a word and which land
on the beat.
LIMIT: separating voice from music from SFX needs a separator
(e.g. Demucs). If it is not installed, measure the mixed audio
and say so plainly — do not invent a split.

### 2e. Colour and captions
- From the contact sheet, name the palette: background, text,
  accent, and their hex codes (sampled from frames). Record the
  ratio (e.g. 60-30-10).
- For captions: words per frame, font size (relative to frame
  height), position (centre / lower third), case (upper / lower),
  emphasis style (bold word, colour word), and how captions
  enter (pop, type, fade).
- If caption text must be read from frames, use OCR (e.g.
  Tesseract) or read them by eye. On Mac, Apple's built-in text
  reader does this; on Windows use Tesseract or manual reading.
  Say which method was used.

## 3. Verify with your eyes (never skip this)

Before writing the study, look at the contact sheets and the
cut frames yourself (the agent is multimodal — open the images
and inspect them). Check:
- Did the scene detector miss a cut or invent one? (Flash =
  two cuts, whip = one.)
- Is the zoom amount right? (Measure it: subject size before
  vs after the punch-in.)
- Are the colours the ones you named? (Sample, don't guess.)
- Do the captions really say what the transcript says?
Only numbers that are measured OR seen go into the study.

## 4. Write the study

Save as `studies/<style-name>-study.md`. Every claim carries
its measurement or its exact timestamp. Template:

```
# Style Study — <style name>
Reference: <link or file>, <duration>, <resolution>, <fps>
Measured: <date>, tools: FFmpeg <version>

## Pacing
- Total cuts: <N> in <duration> — average shot <X>s, longest <Y>s, shortest <Z>s.
- Cut rhythm: <e.g. cuts land on the beat every 2s; voice leads, cuts follow words>

## Cut table (timestamp — type — what happens)
- 0:00 — <type> — <what changes on screen>
- ...

## Motion
- Zooms: <punch-in amounts, e.g. 100% → 115% over 0.5s>
- Camera: <static / push-in / Ken Burns / whip>

## Colour
- Palette: <hex codes + ratio>. Background <...>, text <...>, accent <...>.

## Captions
- Words per frame: <1–3>. Size: <...% of frame height>.
  Position: <...>. Case: <...>. Entry: <pop/type/fade>.

## Sound
- Loudness: <LUFS>. Mean volume: <dB>. Music drops at: <timestamps>.
- SFX map: <timestamp — effect — what it marks>.
- Cuts on words vs on beats: <...>.

## What NOT to copy (content)
- <footage, voice, music, logo, words of the reference — listed so the
  editor never reuses them>
```

## 5. Build the editor (never start from zero)

- Start from the CLOSEST editor you already have (an existing
  skill, a previous study, or the AI Master Video Skill's Route
  A / Route B). If the reference has flash cuts, start from a
  flash-cut editor. Say which one you started from.
- Save the editor as `editors/<style-name>/EDITOR.md`:
  - The pacing rules, cut rules, caption rules, colour rules,
    and sound rules from the study, written as instructions.
  - The Hyperframes composition skeleton: one `index.html`,
    scenes as timed clips (`data-start` / `data-duration`),
    text as real HTML text, GSAP timelines on
    `window.__timelines`, palette and caption system as CSS.
  - The SFX map and music-drop rules.
- The editor is a living file. Feedback (step 7) is appended
  to it as rules, with dates.

## 6. Test on yourself + grade (the scorecard)

1. Take the owner's own raw recording (or script + assets)
   and render it in the new style with Hyperframes.
2. Measure the render the SAME way as the reference (step 2):
   cut count, shot lengths, caption words/size, colours,
   loudness, SFX placement, music drops.
3. Score it side by side. Scorecard (0–3 per row, 30 total):

| # | Row | Reference | Render | Score |
|---|-----|-----------|--------|-------|
| 1 | Pacing (avg shot length ±20%) | | | /3 |
| 2 | Cut count (±15%) | | | /3 |
| 3 | Cut types match | | | /3 |
| 4 | Zoom amounts match | | | /3 |
| 5 | Caption words per frame | | | /3 |
| 6 | Caption size / position | | | /3 |
| 7 | Colours match | | | /3 |
| 8 | Loudness (±1 LUFS) | | | /3 |
| 9 | SFX placement | | | /3 |
| 10 | Music drops | | | /3 |
| | TOTAL | | | /30 |

Pass bar: 20+/30 AND pacing (row 1) scores at least 2.
Report the scorecard to the owner with the render. Never
present a render as finished without its scorecard.

## 7. Refine (feedback becomes rules)

Show the owner the render + the scorecard. Whatever they say
("the captions are too big", "the cuts feel slow") goes into
`editors/<style-name>/EDITOR.md` as a dated rule, e.g.:
`- 2026-11-28 (AH): captions 10% smaller than the reference;
  cuts 0.3s faster in the hook.`
Every use makes the editor better. Version the editor when a
rule changes its behaviour.

## 8. File layout

```
<project>/
  references/            # the reference videos (owner downloads)
  studies/
    <style-name>-study.md
  editors/
    <style-name>/
      EDITOR.md          # the reusable editor (rules + skeleton)
      index.html         # Hyperframes composition template
  output/                # test renders + scorecards
```

## 9. Install in Antigravity

- Copy this folder to `<project>/.agents/skills/reverse-engineering/`
  (the Antigravity skills folder; same layout as the ytb skills
  route: `.claude/skills` → `.agents/skills`, read GEMINI.md
  first if the project has one).
- Or paste this SKILL.md into the agent as the working brief for
  one style. The brief route needs no install.
- Requirements on the owner's PC: FFmpeg (for measuring),
  Node.js 22+ (for Hyperframes rendering). No account, no paid
  tool, no cloud.

## 10. Limits (say these plainly, never hide them)

- This skill measures a STYLE. It cannot download a video's
  footage, voice, music, or words for reuse — and it must not.
- Caption OCR and face detection on Windows need Tesseract or
  manual reading (no Apple text/face reader). Say which method
  was used.
- The full pipeline in Antigravity (Gemini) is NOT verified to
  match Claude Code frame-for-frame; the measuring (FFmpeg) and
  the rendering (Hyperframes) are tool-based and transfer, the
  model's judgement does not automatically transfer.
- A first render is never the final render. The scorecard +
  the owner's review gate apply every time.
- Never promise a one-shot edit, a fixed cost, or a fixed
  score. The scorecard is a measurement, not a guarantee.

## 11. Sources

- Jad M.H, "How To Steal Any Editing Style With AI (Properly)",
  https://youtu.be/23jiBtv5Uuo (Video 16).
- Joseph, "How to Edit VIRAL Talking Head Videos Using Fable
  5.2!", https://youtu.be/lnF3TUIWkO4 (Video 15 — Figma
  breakdown method).
- AI Master Video Skill (Route A code-built motion, Route B AE
  craft, sound design, QC/delivery).
