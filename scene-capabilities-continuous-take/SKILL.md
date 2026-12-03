---
name: scene-capabilities-continuous-take
description: Presents what a product or company offers (e.g. mobile apps, websites, dashboards, e-commerce, custom products, or any feature list) as one continuous take in which each product is made out of the previous one through shape morphs, driven by a cursor and a screen-studio camera, timed to narration and music beats. Adapts launch-film motion language (dot → pill → iris → screen → device → window → page → card → order states → flood → grid). Use for "services showcase", "features section", "what we build", "capabilities" scenes.
---

# Capabilities: one continuous take

## Intake

Read `video-brief.md`, `docs/creative-direction.md`, mockups from `product-mockups`.
Ask only what's missing:
- Capabilities to show, in order (2–6)? Each needs a hero mockup.
- Does the narration name each one? (Yes, each name lands on its visual (Recommended) / Narration is general)
- Motion reference to adopt closely? (link; study it with `motion-language` first)
- Beats per capability? (5 beats ≈ 3 s at ~100 BPM (Recommended) / 4 / 6)
- Start from the logo? (Yes: the logo folds into its dot (Recommended) / Start from a pill/button)

## Morph-chain library
Pick links so each capability's hero emerges from the previous object:

| From | Mechanism | To |
|---|---|---|
| Logo | elements fold into the logo's dot (accordion squeeze), dot turns ink | dot |
| Dot | grows into a pill; label rises from a mask line on the spoken word | pill |
| Pill | click → morph to circle, 6 iris blades close, snap open onto a screen | app glimpse |
| Circle | grows into a rounded screen; bezel grows out of its edge; camera pulls back | phone |
| Phone | island stretches like liquid, pinches off (goo), flies up | blob |
| Blob | grows into a window; an ink cover rolls up like a blind | website |
| Website | cursor drags the window edge; layout reflows (rect interpolation); chrome becomes a bezel | responsive phone |
| Phone page | CTA press → notification card flies out; page pushes away | dashboard |
| Dashboard | count-ups, chart draws, toggle morphs data; a table row is clicked | row |
| Row thumbnail | shared-element grows into the product image | store page |
| Store | swatch paints across; add-to-cart; thumbnail arcs into cart | cart icon |
| Cart icon | expands into one ink shape morphing through states (✓ → paid → on its way → delivered ✓) | ✓ circle |
| ✓ circle | floods edge to edge (overscale, ~0.3 s), holds a beat | ink frame |
| Ink | contracts into a tile; grid unfolds like a paper map (centre, plus, corners) | many solutions |
| Grid | tiles collapse to dots; one "different" dot stays | idea dot |
| Idea dot | frosted-glass modules snap around it in 3D (custom product) | structure |
| Structure | compresses into the next scene's shape (e.g. a wide pill) | next scene |

Skip or reorder links to fit the list; invent new links with the same rule (the new
thing grows out of a part of the old thing).

## Timing
- Anchor each capability's narration word on a beat (`place(..., beat(n))`), and its
  hero moment on the same beat; cut long list lines into per-item clips (see `voiceover`).
- Something happens on every beat; one hero action per beat.
- Camera pushes in for detail (booking sheet, chart toggle, swatch), then returns.
- The cursor path is a waypoint list keyed to the click frames; clicks squash it and
  emit a ring; it scales with the camera.

## Implementation (Remotion)
- One orchestrator component with a table of key frames (`SV.fold, SV.pill, …`) all
  computed from `beat(n)` and narration words; each mockup is a prop-driven component.
- Render only what's on screen per frame range; shared elements use temporary flying copies.
- Export the key frames for the sound map (each link gets its own sound type).

## QA
Contact sheets every ~0.5 s across the take; check the label never peeks before it
rises, windows fill the 9:16 frame, the camera never crops the hero awkwardly, text in
mockups is shaped correctly, and every link reads as one object becoming the next.
