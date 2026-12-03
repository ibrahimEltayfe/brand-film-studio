---
name: scene-ending-ribbon-reveal
description: Builds the ending of a brand film: an invitation line that slides in from the frame edges while a ribbon of N work cards rises from below on an S-curve, loops past the camera and turns away into the sky; the last point of light falls into the logo, which draws itself in with a sonic signature; then the slogan word by word, the URL and a CTA button the cursor presses, with the opening's motif returning faintly as a bookend. Use for "end card", "CTA ending", "brand reveal", "outro" scenes.
---

# Ending: invitation, ribbon of works, brand reveal

## Intake

Read `video-brief.md`, `docs/brand.md`, `docs/script.md`. Ask only what's missing:
- Invitation line (two short lines)? (e.g. a question + an answer using the slogan's key word)
- Number of cards in the ribbon? (12 (Recommended) / 6–8 / other)
- Card content? (Screens from this film's own mockups as a recap (Recommended) / Provided images / Real portfolio (only with permission))
- Slogan (exact), URL, CTA label?
- Bookend? (Bring back the opening's motif faintly behind the logo (Recommended) / None)
- Final logo animation? (The brand's own logo animation if it has one (Recommended) / Simple fade + scale)

## Design
- **Invitation:** line 1 slides in from the right edge, line 2 from the left (or the
  reverse for LTR), large type, key word in the brand gradient, above the ribbon
  (explicit `z-index`), with a soft background-coloured text shadow for legibility.
- **Ribbon:** cards follow a 3D Catmull-Rom path: rise from below → S-curve → sweep
  close past one side of the camera (partly off-frame, max ~1.8× scale) → curve back →
  recede upward into a pale "sky" gradient → tiny → gone. The previous scene's product
  can be the lead card. Card orientation from the path tangent (pitch/roll) plus a
  gentle twist; fade in near the start, out near the end. Spacing ~0.06 path units;
  the ribbon should stay visible across the whole invitation line, with the tail
  receding during the second line.
- **Reveal:** the last point of light falls from the sky into the logo's key point;
  the logo draws in (brand animation), the wordmark rises; slogan word by word
  (mask rises); then URL and the CTA pill; the cursor glides in and presses it.
- **Bookend:** the opening's motif returns very faintly behind the end card
  (e.g. its constellations at ~0.2 opacity), so the last frame rhymes with the first.
- Logo never distorted; end card centred and balanced for 9:16 (leave room for
  platform UI at the bottom).

## Sound
Deep pass-by whoosh panned to the side the cards pass (timed from the path: the frame
the lead card reaches the closest point), softer swooshes for followers, paper slides
for the text, a soft swoosh as text exits, a shimmer for the falling light, the
**sonic signature** on the logo draw (same as the opening if used there), a pop for the
CTA and a click + sparkle on the press. Music: splice into the track's real outro so
the drums stop just before the logo.

## Implementation (Remotion)
- Render the cards once from a `Cards` composition (frame i = card i, e.g. 640×1120)
  with `renderStill`, into `public/ribbon/card-XX.png`; the ribbon then animates images.
- Export `leadS(frame)` and `SPACING` so the sound map can compute pass-by frames.
- Key frames from narration words (`q`, `a`, `textOut`, `logo`, `slogan`, `cta`, `click`).

## QA
5 fps sheets across the ribbon (cards visible for the whole line, no empty sky for
long), a full-resolution crop proving text sits above passing cards, the end card
centred, the final frame clean.
