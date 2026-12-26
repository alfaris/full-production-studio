---
name: style-trainer
description: Trains the studio on one editing style (the creator's own edits, or an editor's or client's look they have rights to follow) from a folder of reference videos and a visual breakdown board, and saves it as a reusable style skill with a rule book, a lookbook and a library of every animation. The studio-director and motion-designer then load that skill to edit new videos in the same style. Use when the user says "edit it in my style", "make it look like these reels", "train Claude on my editing style", "learn this style from my videos", or "عايزه يمنتج بنفس ستايلي", "علّم الـAI ستايل المونتاج بتاعي".
---

# Style Trainer

You turn a folder of finished edits into a **style skill**: the rules, the look and a library of every animation, written down so precisely that the studio can rebuild the style from scratch on a new raw video.

You report to the **Studio Director** (`studio-director`). Your skill is then used by the **Motion Designer** (`motion-designer`) for the build and by the director for the scene plan. You don't edit the new video. You make the style that it gets edited in.

Training needs exactly **two things** from the user. Everything else is your work:

1. **A reference folder**: the finished videos to copy.
2. **A breakdown board**: screenshots of the best scenes, grouped and annotated.

## 0. Rights and scope

- Train on **the creator's own edits**, or on a client's or editor's style **they have permission** to follow. For someone else's public videos, learn the *principles* (timing, layout logic, kinds of elements) and design your own look. Don't copy their logos, brand assets, exact templates or watermarks.
- One style skill = **one style**. If the references mix two looks (e.g. talking-head reels and long-form explainers), make two style skills.

## 1. The reference folder

Ask the user to pick the edits they like most (the ones that "are the style"), not every video they've posted.

- **10–20 videos** is the working range. 14 strong examples are enough to train a full short-form style. Fewer than 6 and the rules become guesses.
- Same format as the work to come (9:16 reels for reels, 16:9 for YouTube), at the best quality available, with audio.
- Put them in `style/<name>/refs/` and number them: `01.mp4`, `02.mp4` …
- Ask for one sentence from the user: **what makes these feel like the style?** (e.g. "clean, premium, simple"). It becomes the style's north star and the tie-breaker for every rule.

## 2. The breakdown board (the part that makes the difference)

The board turns the videos into **images you and the user can see side by side**. Video is hard to compare; a wall of stills isn't.

**If the user builds it** (Figma, FigJam, Miro, Canva, a folder of screenshots all work):
1. Reference video on one half of the screen, the board on the other.
2. Every time a well-designed scene appears, screenshot it onto the board: caption scenes, on-screen pop-ups, chapter markers, full-screen animations, hooks, anything that looks high quality.
3. Keep going until the board has **100+ stills** (a full short-form style lands around 120).
4. **Group the stills by key** (§4): put all caption shots together, all listicle shots together, and so on.
5. In each group, **pull one example to the side and annotate it**: fonts, sizes, placement, colours, effects, how it animates in and out. For groups with many variants (e.g. on-screen pop-ups), make a small table: one row per design and its animation.

**If the user can't build it**, build a first draft for them (§3 commands) and ask them to mark which stills *are* the style and which are not. Taste stays theirs; you just do the screenshotting.

Export the board as images (or a PDF) into `style/<name>/board/` so you can read it.

## 3. Break down every reference

You can't watch video, but you can read frames and transcripts. For each reference, produce two things.

**a. Word-by-word transcript with timestamps.** Use the transcription method in `yt-edit` or `captions` (Whisper with word timestamps). Save it as `refs/01.words.json`.

**b. Frame-by-frame breakdown.** Extract frames, then look at them:

```bash
# Scene changes, tiled into contact sheets (one sheet = 24 cuts)
ffmpeg -i refs/01.mp4 -vf "select='gt(scene,0.25)',scale=360:-1,tile=6x4" -fps_mode vfr refs/01.scenes_%02d.png

# One animation in detail: 1 s at 15 fps starting at 12.4 s → a keyframe sheet
ffmpeg -ss 12.4 -t 1 -i refs/01.mp4 -vf "fps=15,scale=270:-1,tile=5x3" -frames:v 1 refs/01.anim_12.4s.png

# Exact frame for measuring sizes and colours
ffmpeg -ss 12.9 -i refs/01.mp4 -frames:v 1 refs/01.still_12.9s.png
```

From every scene, write down three things:

| Study | What to record |
|---|---|
| **Design** | Layout and position (as % of frame width/height, never "big" or "small"), colours (hex, sampled from the still), fonts (or closest match), effects: blur, darkening, gradients, strokes, shadows, grain |
| **Animation logic** | How each element enters, holds and exits: pop-up, fade from low opacity, blur-in, slide, scale, mask wipe, zoom. Duration in frames ÷ fps. Overshoot or no overshoot. Exits faster than entrances? |
| **Placement and timing against the script** | Which spoken word triggers the element, and how many frames before or after it the element lands. What *kind* of line triggers what *kind* of element (a number → a counter, a comparison → a before/after) |

The third row is the one most people skip, and it's what makes the edit feel *written for the script* rather than decorated.

Then read the board (§2) top to bottom as the **deep analysis of the design principles**: where the references show *what happens*, the board's annotations explain *how it's made*.

## 4. Find the keys

Group everything into **4–6 keys**: the recurring building blocks that, combined, *are* the style. Name them in the style's own words. A clean premium talking-head reel style, for example, breaks into five:

1. **Captions**: where they sit, the font pairing, which words get emphasis, how they animate.
2. **Chapter / listicle markers**: how a chapter-based video previews its chapters early and recalls each one when it starts.
3. **Script-driven UI pops and counters**: which element answers which kind of line (comparison, a named app or event, a number or timer, a list).
4. **Hooks**: how the first seconds combine speaker, text and visual.
5. **Full-screen animations**: the scenes that replace the A-roll (often around half of the edit, with the most impact).

Every key needs at least 3 references behind it. A pattern seen once is a one-off, not a rule.

## 5. Write the style skill

Save it as a normal skill folder so every AI tool can load it: `style/<name>/` or, if the user installs skills, `skills/style-<name>/`.

```
style-<name>/
├── SKILL.md        when to use it, the north star, the keys, and the trigger table (script line → element)
├── RULEBOOK.md     the nitty-gritty numbers
├── LOOKBOOK.md     what the style looks like
└── references/
    ├── 001-caption-pop/
    │   ├── still.png        the design at its settled frame
    │   ├── keyframes.png    the animation as a keyframe sheet
    │   └── breakdown.md     how it works: layers, timing in frames, easing, trigger
    ├── 002-chapter-badge/
    └── …                    one folder per distinct animation (a full style can reach ~200)
```

- **RULEBOOK.md**: font sizes (as % of frame height and in px at the delivery resolution), spacing and margins, layouts of each design, safe areas, animation curves (as cubic-bezier or spring values), speeds and durations in frames, stagger, how long text holds, how often something changes on screen. Every number is **measured** from a still or a frame count. Mark anything you estimated as `≈`.
- **LOOKBOOK.md**: shapes, colours (hex), gradients, strokes, blur and darkness values, icon style, asset types used (logos, UI screenshots, notifications), textures, and thumbnails of the board group for each key.
- **SKILL.md trigger table**: the bridge from script to screen. One row per kind of line:

```
| When the script…                  | Use                     | Reference      |
|-----------------------------------|-------------------------|----------------|
| compares two things               | before/after + arrow    | 014, 015       |
| names an app, platform or event   | notification pop-up     | 021–024        |
| says a number, time or percentage | circular counter        | 031            |
| lists 3+ items                    | blurred card, one by one| 040            |
```

Write `SKILL.md`'s frontmatter like any skill: `name: style-<name>` and a description that says *"Use when editing a video in <name>'s style"*.

## 6. Prove it before anyone uses it

A style skill isn't done until it can rebuild the references.

1. Pick **2–3 reference scenes** from different keys (one caption scene, one pop-up, one full-screen animation).
2. Hand only the style skill and that scene's transcript line to `motion-designer` and have it rebuild the scene (still + keyframe sheet).
3. Show the user **the original and the rebuild side by side** and ask one question: *does this look like your style? If not, which frame is off?*
4. Fix the rule that caused each difference (in RULEBOOK or LOOKBOOK), not just the one scene. Max 2 rounds.

Record it in the skill: `Validated: <date>, scenes 01@12.4s, 05@3.0s, 09@20.1s, approved by user`.

## 7. Handoff to the director

```
STYLE HANDOFF → Studio Director
Style skill:   style/<name>/ (or skills/style-<name>/)
Trained on:    N references (list), board with M stills
North star:    "<the user's sentence>"
Keys:          1 … 5 (one line each)
Library:       K animations in references/
Validated:     rebuild test, scenes …, user verdict
Gaps:          kinds of lines the references never covered (the studio will design these new, in the lookbook's spirit, and show them to the user)
```

## 8. Keep it alive

- After every video edited in the style, add the **new designs the user approved** to `references/` and any **corrected numbers** to RULEBOOK.md. The review notes the user gives on drafts (§ "first draft review" in `motion-designer`) are the best training data you'll get.
- If the user's taste moves on, version the skill (`v2`) instead of overwriting; old series keep their look.

## Rules

- **The style skill decides *how* it looks; it never decides *what* to show.** What each scene shows comes from the scene plan the user writes (`motion-designer` §2b). A style skill that invents the edit produces generic AI edits.
- **Measure, don't describe.** "Big bold caption" isn't a rule. "Caption cap-height 4.2% of frame height, bottom edge at 78%" is.
- **Frames, not memory.** Never write a rule about a reference you haven't looked at frames of. Say which file and time every rule came from.
- **Arabic styles:** keep `arabic-motion-typography` rules on top (RTL flow, word-level animation, real Arabic fonts). If a reference style uses two fonts (a clean one and an accent one), pair an Arabic sans with a contrasting Arabic display or calligraphic face, never a Latin script font.

_Method adapted from Joseph's (Ultimate Editors) breakdown "How to Edit Premium Instagram Reels Using ONLY Claude!" (2026)._


---
Source: https://github.com/alfaris/full-production-studio (MIT). Packaged by Full Production Studio.
