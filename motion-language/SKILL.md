---
name: motion-language
description: Defines and applies the motion design and cinematography of a video: studies a motion reference frame by frame (including prompt-motion.com style references), extracts its techniques, then sets rules for transitions, springs, camera (screen-studio push-ins), cursor-driven interaction and continuity. Includes Remotion techniques for deterministic animation. Use when the user gives a motion reference, says "make it cinematic", "better transitions", "adopt this motion style", or before building scenes.
---

# Motion language

## Intake

Read `video-brief.md` and `docs/creative-direction.md`. Ask only what's missing:
- Motion reference(s) to adopt? (links; "adopt its distinctive language" vs "loose inspiration")
- Cursor-driven interactions? (Yes, real clicks/drags (Recommended) / No cursor)
- Camera? (Continuous take with push-ins (Recommended) / Cuts between shots / Static)
- Energy? (Something happens every beat (Recommended) / Calm and spacious)

## Studying a reference (do this before writing scenes)
1. Open the reference page; read its prompt/description in full.
2. Find the video source (`document.querySelector('video').currentSrc`), open the media
   URL directly so the canvas isn't cross-origin, then build **contact sheets** in-page:
   seek to t, wait for `seeked` + ~250 ms, `drawImage` into a grid (e.g. every 0.5 s,
   then every 0.25 s around transitions). Screenshot the sheet.
3. Write down: shot list with timestamps; each transition's mechanism (what shape
   becomes what); timing (beats per idea); recurring devices; what's banned.
4. Translate to the brand: what to keep exactly, what to adapt (RTL direction, brand
   palette, cultural fit), what to drop. Record it in `docs/creative-direction.md`.

## Default motion rules
- **One continuous world:** each scene is made out of the previous one (dot → pill →
  iris → screen → device → window…). No crossfades, blur-ins or brightness "developing"
  as primary transitions; no repeated transition back-to-back.
- **Shapes change shape:** text rises from mask lines, icons pop on springs, bars draw
  across, pages push, a flood of one colour covers the frame (overscaled past corners,
  ~0.3 s), holds a beat, and contracts into the next scene.
- **Springs over eases** for physical things; brand easing curves for UI.
- **Cursor drives change:** real clicks (press squash + ring), drags, long-presses; it
  scales with the camera.
- **Camera:** screen-studio push-ins that follow the action (scale 1.08–1.2 on the
  detail, then back), never random zooms.
- **Rhythm:** important events on music beats; one hero action per beat.
- **Reading direction:** in RTL films, flows and progress run right → left; logos never mirror.
- **When a transition is rejected,** derive the replacement from the brand's own idea
  (the logo's line extending and opening into light; the product's core metaphor), not
  a generic glow/flash/zoom.

## Remotion techniques
- Everything is a pure function of the frame. No CSS transitions/animations, no timers.
- Precompute paths at module load (cursor waypoints → Catmull-Rom; a lagging "light" =
  exponential follow computed from frame 0) so every frame is deterministic and sound
  events can read the same frames.
- A value with many targets = sum of one spring per change (`springChain`).
- Morphs: interpolate rect (x, y, w, h, radius) between states; shared elements jump
  between components by rendering a temporary "flying" copy.
- Iris: 6 half-plane blades rotated 60°, inner edge at aperture distance, clipped to a circle.
- Liquid pinch: SVG goo filter (blur + alpha threshold).
- Glass: translucent gradient, white rim, inset highlights, soft purple-tinted shadow,
  chromatic inner edges; magnifier = scaled copy of the scene inside a clipped capsule.
- CSS 3D cards (`perspective` + `preserve-3d`): give overlaid text an explicit
  `z-index`; verify occlusion at **full resolution** (small thumbnails mislead).
- `@remotion/noise` `noise2D(seed, x, y)` for organic drift.
- Time everything from the master timeline (beats + narration words), never from
  hard-coded seconds.
