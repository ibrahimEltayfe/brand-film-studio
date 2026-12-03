---
name: scene-opening-constellations
description: Builds a cinematic opening where a cursor-driven flashlight explores darkness, reveals floating idea lines and particles, wakes stars in the brand's colours that connect into designed constellations (the product's offerings, then one traced on the real logo), builds ambient light, and reveals the real logo with a brand-derived transition (default: the logo's line extends across the frame and opens into light like a horizon). Use for "ideas in the dark" openings, flashlight/constellation intros, or any logo reveal that should feel discovered rather than stamped.
---

# Opening: ideas in the dark → logo

## Intake

Read `video-brief.md`, `docs/brand.md`, `docs/script.md`. Ask only what's missing:
- How many constellations? (Default 5–6: one per offering + the logo, last.)
- What shape is each? (Default: simple icons of the offerings, e.g. phone, browser,
  chart, bag, building block; the last one traced on the logo's own geometry.)
- Reveal transition? (Logo line opens into light (Recommended) / Dot ignites and the
  mark draws in on dark, then dark fades to light by expanding mask / Describe)
- Cursor visible? (Yes, it drives the light and clicks the logo (Recommended) / No, light moves alone)
- Narration in this scene and its sync words? (e.g. click on "with you", light opens on "the right solution")
- Target length? (Default ~10–12 s at a calm pace)

## Design
- **Start completely black.** The cursor appears; a soft warm pool of light switches
  on beneath it (warm white core + faint brand-tint edge; no harsh hotspot).
- **Inside the pool only:** delicate idea threads (thin curved lines in the brand ray
  colours, drifting with noise) and tiny dust particles. Use an SVG mask from the
  pool's radial gradient so they exist only where the light is.
- **Light follows the cursor organically:** eased waypoints (slowing over each
  constellation) + exponential lag; a faint fading trail behind it (low opacity,
  blurred; never a comet streak).
- **Stars** (free background stars + constellation stars) activate the first frame the
  beam passes within ~0.8 R: pop (overshoot), glow in brand colours, hold a few
  seconds, then fade to a dim remnant.
- **Constellations** draw line by line as both ends are lit (gradient strokes from star
  colour to star colour, ~14 frames each). Make them intentional: recognisable,
  slightly organic. The **last constellation is traced on the exact logo geometry** at
  the position where the logo will appear, so the logo literally comes from the stars.
- **Ambient build:** after the last sweep, the background lifts smoothly from night to a
  deep brand-tinted dusk; every constellation glows together.
- **Reveal (default "line opens into light"):**
  1. The beam gathers (shrinks) into the logo's key point (e.g. its dot); the cursor clicks it.
  2. The logo constellation hands over to the real mark, drawn in with the brand's own
     logo animation if it has one (stem → dot pop → rays staggered), with a soft glow.
  3. The mark's line extends edge to edge as a thin brand-gradient beam.
  4. The night opens upward and downward from that line (vertical band mask with a
     feathered edge; the beam splits into two edges travelling to the frame edges,
     with a faint haze ≤ 0.25 opacity). Lands on the music's first beat.
  5. The wordmark rises from a mask line; background minimal so the logo dominates.
  Never use a glowing ball / white flash disc.
- Logo: real artwork, original proportions and colours, never redrawn or mirrored.

## Pace
- Calm and discovering: ~1.1–1.3 s per constellation, ~30–36 frames between waypoints.
- **To shorten, remove a constellation (and its path segment); don't speed up the pace.**
  Keep the removed shape's area reserved so the background star field doesn't shift.

## Implementation (Remotion)
- `opening/data.ts`: constants (`cursorIn, lightOn, ambientStart, focus, click, ignite,
  line, open, openEnd, wordmark, end`), waypoints, precomputed `CURSOR[]`/`LIGHT[]`
  from frame 0, `lightRadius(f)` (ramp in, breathing, focus contraction), stars and
  edges with activation frames, `GROUP_COMPLETE[]` (skip removed groups).
- `Opening.tsx`: dark world (SVG: dusk gradient, pool, trail, masked threads/dust,
  edges, stars, then the logo layer with glow) and light world (canvas + logo layer)
  composited with a CSS `mask-image` linear gradient around the line.
- Export the event frames so `music-and-sound` can place: beam-on, a tuned glass ping
  per star (pitch by height, pan by x), a soft tone per completed constellation, a riser
  into the click, the click, the sonic signature on the logo draw, an airy swell as the
  light opens.
- Hand off: the scene's last frame equals the next scene's first frame (same logo,
  same position).

## QA
Contact sheet every ~20 frames, plus every 4 frames across the reveal; check that
every constellation star is reached (`act` finite), that the logo position matches
the next scene exactly, and narration sync words land where intended.
