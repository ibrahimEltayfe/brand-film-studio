---
name: scene-process-pill-switch
description: Explains a working process (any number of steps, e.g. listen → plan → design → build → launch) as a wide pill switch whose dark well holds a pixel-art panorama of the steps, with animated step titles above, a glass-lens knob that magnifies the step under it column by column, everything already passed alive in colour, and a pixel traveller that changes form at every step border in a dithered dissolve with sparkles. Use for "our process", "how it works", "steps", "workflow" or "journey" scenes.
---

# Process: pill switch with a pixel panorama

## Intake

Read `video-brief.md`, `docs/brand.md`, `docs/script.md`. Ask only what's missing:
- Steps (3–6), exact titles, in order? (Take them from the brand's site if it lists them.)
- A short "what you get" line per step? (Use the site's wording (Recommended) / Skip)
- Pixel vignette per step? (I'll design one per step (Recommended) / Describe each)
- Traveller forms per step? (I'll design (e.g. idea bulb → pencil → pen → robot → rocket) / Describe / One character throughout)
- Sparkle colour? (Amber (Recommended) / Brand accent)
- Direction? (Follows reading direction: RTL right → left (Recommended for Arabic) / LTR)

## Design
- **Switch:** wide capsule centred in frame; light outer frame (brand surface, border,
  soft shadow) grows around a dark inset well (inset shadow).
- **Panorama:** one segment per step painted as pixel art (e.g. 31 × 37 art pixels per
  segment, ~6 px per art pixel): dithered night sky bands, sparse stars, a ground line,
  one readable vignette per step, quiet dashed posts at borders. Limited palette from
  the brand plus one accent (e.g. amber).
- **Alive vs not yet:** two layers of the same image: colour and a darkened monochrome.
  Show colour on the side already passed (RTL: right of the knob), mono ahead.
- **Knob = glass lens:** capsule ~1/4 of the well; shows the colour panorama magnified
  ~1.6×, offset snapped to whole art columns ("column by column"); rim light,
  top specular, faint cyan/pink chromatic inner edges, drop shadow, a warm glow on the
  page under it.
- **Traveller:** 9 × 11 sprite per step, two walking frames, standing on the ground line
  in the lens. At each border: Bayer-matrix dithered dissolve old → new over ~10 frames,
  plus a burst of plus-shaped sparkles.
- **Titles:** step number (tabular Latin) + title (large) above the switch, entering
  from a mask line and exiting crisply when the next arrives; a small eyebrow
  ("How we work" in the brand's language) above. Optional "you get: …" chip below.
- **Fill the frame (9:16):** giant faint step numeral behind (gradient text, rolls
  with the steps), glossy reflection of the switch below (flipped, masked, ~15%
  opacity), slow camera push-in (1.0 → 1.06).

## Timing
- Knob crosses border k exactly when the narration names step k (`wordAt(line, word) - 4`);
  between borders it eases. Ends at the line's last word; if the line is short, anchor
  the line one beat later rather than holding a static frame.
- Footsteps (very soft), a different 8-bit tone at each border, a tiny sparkle sound.

## Implementation (Remotion)
- `process/pixels.ts`: palette, `scenes(put)` painter with `rect`, `disc`, `dither`;
  `panorama()` paints colour + mono into canvases once and caches data URLs; sprite
  maps as string arrays; `dissolve(a, b, p)` with a 4×4 Bayer matrix.
- `Process.tsx`: `<Img>` with `image-rendering: pixelated`, `clip-path: inset(...)` at the
  knob for alive/mono, the lens as a clipped scaled copy, sprites as SVG rects.
- Hand-off in: the previous scene compresses into the well's capsule. Hand-off out: the
  well can split into the next scene's shapes.

## QA
Full-resolution crops of the lens at each border (dissolve + sparkles visible), titles
never overlapping the eyebrow, every vignette readable at small size.
