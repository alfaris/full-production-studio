# Premium talking-head reels: element vocabulary

Load this when the project is a short-form talking-head video (Reels, TikTok, Shorts) aiming for a clean, premium, simple look, **and no trained style skill exists** (`style-trainer`). If a `style-<name>` skill exists, it wins: use its rule book and lookbook, and read this only for gaps.

These are the patterns behind a well-known premium reel style, written as kinds of elements, not one creator's brand. Pick fonts, colours and exact sizes in the Motion Spec (§2a). Measure your own references if you have them.

## 1. Captions (the base layer)

- **Thirds layout.** Split the frame into thirds. The speaker's face lives in the upper two; captions sit in the **lower third**.
- **Caption bed.** Darken and blur the lower third (a gradient from transparent to ~40–60% black plus a soft background blur) so text reads over any footage without a hard box.
- **Two fonts.** A clean sans for the regular words and a contrasting **accent face** (a serif italic or script) for the one or two words that carry the line's meaning.
- **Place the accent words first.** Set the 1–2 accent words, then fit the rest of the sentence into the gaps around them in the sans. The layout follows the meaning, not a fixed line break.
- **Animation: pop-up + fade + blur-in.** Each caption rises a little, fades in from low opacity and starts slightly blurred (≈ 0.25–0.4 s, ease-out). Exits are quicker or a straight cut to the next caption.
- **Arabic:** right-to-left, animate whole words, never letters. The accent face is a contrasting **Arabic** display or calligraphic font (see `arabic-motion-typography`), never a Latin script.

## 2. Chapter / listicle markers

For chapter-based videos ("three steps", "five mistakes"):

- A **numbered badge**: a simple shape (e.g. a rhombus) with a slight gradient, a thin outer stroke and the number centred.
- **Preview early.** Show all chapter badges together in the first seconds, right when the speaker names how many there are. It promises the structure.
- **Recall each one.** When a chapter starts, bring back the same badge with the chapter's name next to it. Same shape, same animation (pop-up + fade) every time.

## 3. Script-driven UI pops and counters

Pick the element from **what the line says**. Each one appears on the word that triggers it.

| When the line… | Element |
|---|---|
| compares two things, or shows a change | **Before / after**: one object on the left, one on the right, linked by one clean, simple arrow |
| names an app, a platform, a payment, an event | **Notification pop-up**: blurred card, the app's logo, one line of text like a real notification (e.g. a payment notification for a money hook) |
| says a time, a count, a percentage | **Circular counter**: grey ring as the track, accent-colour ring as the progress, the number counting up in the middle |
| lists several things | **Blurred card** that pops up, with the items revealed **one at a time** in the order they're said |

Use logos and UI only where the creator has the right to show them, and never fake a real company's notification as proof of a result that didn't happen.

## 4. The hook: speaker + text + visual

Build the first 1–3 s from three pieces:

1. **Speaker.** Frame so the speaker's **eyes sit on the upper-third line**. The viewer sees a face and connects at once.
2. **Text.** Read the hook line and ask: *what about this makes the viewer want to keep watching?* Put **that** on screen, in the caption style but bigger.
3. **Visual.** Ask: *what can I show that supports the text?* For example, a pop-up of what the video will teach, a timer if the promise is "in 60 seconds", or the chapter badges if the line says "three steps".

## 5. Full-screen animations

These replace the A-roll. In this style they take up **around half the edit** and carry the most impact. Choose by what the line needs:

| Kind | Use it for |
|---|---|
| **Listicle / timeline scene** | Moving the viewer from one point to the next: a timeline, chapter cards, text and elements sliding by |
| **Single-element showcase** | One thing fills the frame: a screen recording, a sample, a result |
| **Full-screen text** | A key sentence: background and text in strong contrast so it's read, not just seen |
| **Out-of-screen zoom** | Pulling back out of the A-roll to reveal other screens or examples, then panning between them (e.g. from "raw footage" to "final edit") |

## 6. Pattern breaks

A line that turns the story (a problem, a twist, "but 90% give up…") can break the pattern: **track the speaker's face** (keep the tip of the nose in the centre of the frame) with a slow punch-in, **desaturate** the picture, and ask `sound-designer` for **reverb** on that line. Keep it to one or two per video.

## 7. Rhythm

- Something changes on screen every 2–4 s (the stage 3 gate).
- Restraint inside each scene: one focal point, one accent colour.
- Consistency across scenes: the same element type always animates the same way.
