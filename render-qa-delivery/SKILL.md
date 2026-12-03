---
name: render-qa-delivery
description: Renders, inspects and delivers a video to a premium standard: technical specs, stills and contact sheets after every scene, half-resolution draft reviews, full-resolution QA crops, the final render, loudness mastering, SRT, poster frame, credits and a production doc, plus the non-negotiable quality and honesty rules. Use when the user asks to render, export, check, review, master or deliver a video, or before saying a video is finished.
---

# Render, QA & delivery

## Intake

Read `video-brief.md`. Ask only what's missing:
- Resolution / fps / duration? (1080×1920, 30 fps, 45–55 s (Recommended) / 1920×1080 / 1080×1080 / other)
- Codec & quality? (H.264 CRF 16, AAC 320k (Recommended) / ProRes / HEVC)
- Deliverables? (multi-select: Mastered MP4 / SRT / Poster frame / Captioned version / Credits / Project notes)
- Loudness? (−14 LUFS, ≤ −1 dBTP (Recommended) / −16 / −23 broadcast)

## Continuous checking (while building)
- Bundle once, render many stills fast: `npx remotion bundle --out-dir=build`, then a
  script using `renderStill({ serveUrl: "build", composition, frame, scale })` that also
  tiles a contact sheet with ffmpeg (`format=rgba` on inputs and blank tiles, sizes from
  the composition, not hard-coded).
- After each scene: a sheet at ~0.5–1 s intervals; around transitions, every 3–5 frames.
  Look at it before moving on, and say what you saw.

## Draft review (whole film)
- Half-resolution draft: `npx remotion render <Comp> out/draft.mp4 --scale=0.5`.
- Per-second strip (`ffmpeg -vf fps=1,scale=150:-1,tile=…`): story flow, dead frames,
  empty frames, compositional balance in 9:16.
- 5 fps strips around complex moments.
- Full-resolution crops (`crop=`) for typography, occlusion, overlaps; small
  thumbnails mislead (e.g. text that looks hidden by a 3D card is actually on top).
- Audio: integrated loudness and peak (`ebur128=peak=true`), spectrogram of music
  edits/splices, narration vs music balance by design levels.
- Fix, re-render, re-check. Never render once and call it done.

## Final
1. `npx remotion render <Comp> out/<name>-raw.mp4 --crf=16 --audio-codec=aac --audio-bitrate=320k`
2. Master (see `music-and-sound` §6): two-pass loudnorm with limiters → `out/<name>.mp4`;
   verify I ≈ −14 LUFS, peak ≤ −1 dBTP, picture copied untouched.
3. SRT (see `typography-localization`).
4. Poster: `ffmpeg -ss <end-card time> -i out/<name>.mp4 -frames:v 1 out/<name>-poster.png`.
5. `CREDITS.md`: music (with the exact attribution line to paste into captions), SFX,
   images, fonts, narration status, "all mockups are conceptual".
6. `docs/production.md`: deliverables, how to regenerate (voice swap, rebuild audio,
   render, master, SRT), file map, scripts.
7. Keep any earlier version the user renamed; tidy only your own drafts.

## Non-negotiable rules
1. Visual quality before speed.
2. Original mockups/illustrations over real portfolio screenshots.
3. Never present conceptual visuals as client projects.
4. Never invent statistics, clients, testimonials or achievements; verify every number.
5. The brand's own source defines its identity.
6. No generic AI aesthetics, no slideshow/template feel.
7. Sound is synchronised to picture events.
8. Narration sounds natural in the requested dialect (verify by transcription; say you can't listen).
9. Every scene serves the story; every transition is intentional.
10. Render, inspect, fix, repeat.
11. Never claim a tool, asset or integration worked unless verified.

## Final report to the user
What's delivered (paths, duration, specs, loudness), what's a placeholder (e.g. a
voice blocked by plan/licence), what you couldn't verify (listening), and the one
decision they need to make next, if any.
