---
name: scene-proof-transformer
description: Builds the "why us" proof moment and an idea-to-product transformer: a headline from the brand's own words plus verified facts (count-ups) emerging from the previous shape, which then collapse into a thin rule; a sketched idea wanders above it, a cursor presses a "Continue"-style button, the rule turns out to be a slot, the idea turns to face you, bends over the lip and is fed in, and the real product comes out of the same line on the near side. Use for "why choose us", "our difference", "proof", "stats", "idea becomes product" scenes.
---

# Proof + transformer

## Intake

Read `video-brief.md`, `docs/brand.md` (verified facts), `docs/script.md`. Ask only what's missing:
- Headline? (Use the brand's own "why us" phrase (Recommended) / Write one)
- Which facts? Only from the verified list; each needs its exact on-site wording.
- The idea sketch shows…? (A hand-drawn wireframe of the product that comes out (Recommended) / A napkin note / Describe)
- Button label? (in the brand's voice, e.g. "Let's build it")
- What comes out of the slot? (The real version of the sketched screen in a device (Recommended) / A physical product / Describe)

## Design
**Proof**
- The previous scene's shape splits into one pill per fact (ink pills, white text):
  big number (count-up, tabular) + divider + label in the brand's words.
- Headline above, two lines rising from mask lines; one key word may take the brand gradient.
- Hold every fact fully readable ≥ 1 s (start them right as the scene begins; collapse
  only when the narration moves on).

**Transformer**
- The pills collapse into one thin ink rule across the frame.
- The idea (sketch card, pencil wobble filter on paper texture) drops in above it and
  wanders (noise drift, ±25–50° yaw, slight roll).
- A pill button pops below the rule; the cursor presses it.
- The rule thickens into a slot (dark gap with a glowing brand line inside, a near-lip highlight).
- The idea turns to face you, moves over the slot and is fed in: cut the card into ~8
  horizontal strips; strips near the lip rotate toward the viewer (`rotateX` up to
  ~-55°, slightly darker); everything below the lip is clipped away.
- On the near side, the real product comes out of the same line: clipped below the
  slot, sliding down while unfolding (`rotateX` 70° → 0), same layout as the sketch so
  the transformation reads instantly.
- Start the product emerging while the idea is still feeding: no empty frame.

## Timing
Anchor to narration words: facts on the "because…" line; button press and slot on
"we…"; feed on "your idea"; product emerges just before "real product".

## Implementation (Remotion)
- Key frames object (`DF.start, facts, toRule, idea, press, slot, face, feed, product`)
  from `wordAt()`.
- Sketch as inline SVG (`feTurbulence` + `feDisplacementMap` for pencil, paper noise).
- Export the product screen as a component; it can lead the ending's ribbon.
- Sounds: card fan on split, soft count ticks, line clank, paper drop, click, a
  mechanical slot open, a rolling feed + processing hum, a mellow rise as the product emerges.

## Rules
No invented numbers. If a brief's number differs from the live site, show the site's.
