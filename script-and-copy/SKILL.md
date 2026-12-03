---
name: script-and-copy
description: Writes or refines the narration script and all on-screen copy for a product or brand film in any language or dialect (including Egyptian, Gulf, Levantine Arabic, MSA, English), split into timed lines per scene, with copy rules for short kinetic text. Use when the user provides a suggested script to refine, asks to write a voiceover script, shorten narration, or fix on-screen wording.
---

# Script & copy

## Intake

Read `video-brief.md`, `docs/brand.md`, `docs/creative-direction.md`. Ask only what's missing:
- Language and dialect? (e.g. Egyptian Arabic / Gulf / MSA / English US / other)
- Formality? (Conversational & warm (Recommended) / Professional neutral / Formal)
- Do you have a script? (Write it (Recommended) / Refine mine / Use mine word-for-word)
- Lines that must be spoken **exactly**? (they are never edited, only placed)
- Length? (fit the target duration (Recommended) / as long as it needs)

## Writing the narration

- One line per scene beat; each line is its own audio file later (`vo-01`, `vo-02`…).
- Speaking rate for budgeting: ~2.4–2.8 words/s conversational Arabic, ~2.5–3 words/s
  English; add 0.3–0.6 s per comma/pause. Total speech ≈ 65–75% of the film.
- Structure that works: hook line → the problem/need → what it does (list items get
  their own beats) → how → why it's different → invitation → name + slogan.
- Lists: write them so each item can be cut into its own clip and placed on its own
  visual (e.g. "apps, websites, systems, stores…").
- Write in the brand's voice from `docs/brand.md`; reuse its verbatim phrases.
- Use the user's wording as the foundation; refine only for rhythm, clarity,
  dialect accuracy and brand rules. Say what you changed and why.
- Keep acting directions out of the spoken text; they go into voice settings.
- Ellipses or commas can shape pauses in the TTS text; they never appear on screen.

## On-screen copy

- Short phrases, never the whole voiceover on screen.
- Typography is part of the motion (rises from mask lines, slides from edges,
  word-by-word), not subtitles on top.
- Respect brand copy rules (no diacritics/tashkeel or long dashes if banned, etc.).
- Every claim on screen must be in the verified facts list.

## Output

`docs/script.md`:

| id | Scene | Spoken text (exact) | Est. seconds | Anchor word (lands on the visual cue) | On-screen text |
|---|---|---|---|---|---|

The **anchor word** is the word that must coincide with a visual event (a product
name appearing, a click, a logo reveal). The `voiceover` skill uses it to place the clip.

## When the user asks to shorten
Prefer: trim a clause, merge two lines, or drop a list item that is shown anyway.
Never speed up the read to fit. Show the before/after line and its new length.
