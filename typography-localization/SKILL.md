---
name: typography-localization
description: Sets the typography system and language quality of a video in any script, with a full Arabic/RTL module (correct shaping, RTL order, no disconnected letters, diacritics/tashkeel and long-dash rules, mixed-direction numbers and Latin words), kinetic-type patterns, and Arabic or other-language subtitles exported as SRT from narration word timings. Use when a video has on-screen text, Arabic or other RTL text, captions, subtitles, or "SRT".
---

# Typography & localization

## Intake

Read `video-brief.md`, `docs/brand.md`, `docs/script.md`. Ask only what's missing:
- Fonts? (Use the brand's fonts (Recommended) / Suggest a pairing)
- Subtitles? (SRT sidecar (Recommended) / Burned-in captions / Both / None)
- Caption style if burned in? (Clean lower-third / Word-by-word highlight / Big centred)
- Diacritics and dashes in on-screen text? (follow brand rules; default: none)

## Type system
- Load fonts deterministically (Remotion: `@remotion/google-fonts/<Font>` with only the
  needed weights and subsets; local fonts via `@font-face` + `delayRender` if not on Google).
- Scale for video: hero lines 90–120 px at 1080 wide; titles 60–96; UI text inside
  mockups 15–26 (it's texture, the key labels are big).
- Line height: Arabic ~1.25–1.45 for display, more for body; Latin tighter.
- Key word emphasis: the brand gradient as text fill (`background-clip: text`) only
  where the brand allows it.

## Arabic / RTL checklist
- `direction: rtl` on Arabic containers; never fake RTL by reversing strings.
- Correct shaping: real Arabic font with the needed glyphs; never split words into
  per-letter spans (that disconnects letters). Animate per **word** or per line.
- Numbers and Latin inside Arabic: wrap in `direction: ltr` / `<bdi>`; check "7+",
  "iOS · Android · Web", URLs and prices render in the right order.
- No tashkeel, no em/en dashes unless the brand uses them; keep the brand's punctuation
  (e.g. "..", "،", "؟").
- Line breaks by meaning, not by width overflow; check every line at full resolution.
- RTL flows: progress, timelines and lists run right → left; charts may run RTL in time.

## Kinetic type patterns
- Rise from a mask line (container `overflow: hidden`, text translates up on a spring).
- Slide in from the frame edges (line 1 from the right, line 2 from the left).
- Word-by-word reveal for slogans; count-ups with tabular numerals.
- Swap titles with in/out masks; make the exit faster and complete so no partial glyph
  edge lingers under another element.

## Subtitles (SRT)
- Source: narration word timings + clip placements (`src/data/vo.json`, timeline).
- Curated phrase chunks per clip (meaningful units, ≤ ~28 characters for vertical
  video, no orphan single words, no chunk ending on a preposition), each consuming as
  many spoken words as it contains; fall back to automatic chunking if a new voice's
  transcript has a different word count.
- Display text follows the script (fixes transcription spellings like Latin words in
  Arabic); timing follows the speech. Min 0.8 s per cue, close gaps < 0.35 s, no overlaps.
- Wrap Arabic cues in RLE/PDF marks (`‫ … ‬`) for players that need it.
- Script: `scripts/build-srt.mjs` (bundle the timeline with esbuild so JSON imports work).

## QA
Crop full-resolution frames around every text moment and inspect shaping, order,
clipping, overlaps and legibility over moving backgrounds.
