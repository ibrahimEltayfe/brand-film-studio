---
name: voiceover
description: Produces narration for a video with ElevenLabs (or another TTS): checks the plan and licence, auditions several voices, generates one file per line, verifies every word with speech-to-text, extracts word timings, processes the audio (EQ, de-ess, compression, loudness), and places each line so a chosen word lands on a musical beat. Supports any language or dialect (e.g. Egyptian Arabic). Use when a video needs a voiceover, narration, VO swap, or "a natural <dialect> voice".
---

# Voiceover

## Intake

Read `video-brief.md` and `docs/script.md`. Ask only what's missing:
- Provider? (ElevenLabs (Recommended) / Other TTS / I'll record it myself)
- Voice? (Audition 3–4 for me (Recommended) / Use voice ID … / Describe it)
- Character: gender, age, energy (energetic but natural / calm / bold), warmth, accent;
  what to avoid (robotic, formal register, wrong regional accent, theatrical announcer)
- Speed? (natural, ~1.0–1.05 (Recommended) / brisk / slow)

## 1. Plan & licence check (before anything)
```bash
curl -s https://api.elevenlabs.io/v1/user/subscription -H "xi-api-key: $ELEVENLABS_API_KEY"
```
- `tier: free` → Voice Library voices **and** Voice Design are blocked over the API,
  and output is **not licensed for commercial use**. Tell the user now (one line),
  then continue with a premade voice as a clearly-labelled **placeholder** so the
  edit can be built; the final swap is one script run.
- Note remaining characters; auditions + final + retakes ≈ 3–4× the script length.
- A key may lack `models_read`; that's fine, just call models directly
  (`eleven_v3`, `eleven_v4`, `eleven_multilingual_v2`).

## 2. Audition
- `GET /v2/voices` lists the user's saved voices (often already-picked regional voices).
- Same test line for every candidate (≈ 100 chars, include the brand name, a list and
  a question). Settings: stability 0.5, similarity 0.8, style 0.3–0.4, speaker boost,
  speed 1.0–1.05, `language_code` set.
- You cannot listen. Evaluate honestly with: speech-to-text accuracy, pace
  (words/s), the voice's labelled accent/use-case, and duration; then give the user
  the files to listen to and let them override. Say this limitation explicitly.

## 3. Generate (one file per line)
Script `scripts/generate-audio.ts` (`@elevenlabs/elevenlabs-js`, run with
`node scripts/generate-audio.ts --voice <id> --model <model> [--only 02,05]`):
- `textToSpeech.convert(voiceId, { text, modelId, languageCode, outputFormat: "mp3_44100_128", voiceSettings, seed? })`
- Acting instructions go in settings, never in the spoken text.
- Keep backups of previous reads before regenerating (`public/vo/v1-backup/`).

## 4. Verify every word (speech-to-text)
- `speechToText.convert({ file, modelId: "scribe_v1", languageCode, timestampsGranularity: "word" })`.
- Compare the transcript to the script **word by word**. Dialect-capable models may
  "localise" verbs (e.g. add a present-tense prefix) or change register. If the user
  requires exact wording: try other seeds, then another model; keep the read whose
  transcript matches.
- Sentence-final words can be normalised by the transcriber (a dialect spelling shown
  in the standard form). Compare word durations with an earlier accepted take before
  regenerating; tell the user what to check by ear.
- Save `vo-XX.words.json` (`{ script, heard, voice, model, words: [{text,start,end}] }`).

## 5. Timing data
`scripts/build-vo-data.ts` → `src/data/vo.json` (duration via ffprobe + words). The
master timeline reads only this file.

## 6. Placement (the key idea)
Place each clip so its **anchor word** starts on a visual cue or musical beat:
```ts
place(key, id, anchorWord, targetFrame, trimStart?, trimEnd?)   // at = target - (word.start - trimStart) * fps
```
- Long list lines: cut one file into sub-clips at the silence midpoint between words
  (`cutAfter("item")`) and place each item on its own visual; keep a 2-frame fade at cuts.
- Scene cue frames come from `wordAt(clipKey, word)`, so a new voice re-times the picture.
- Leave ≥ 0.3 s between lines; let lines overlap scene changes (J/L cuts).

## 7. Processing (ffmpeg, per line)
`highpass=f=85, lowpass=f=15000, equalizer=f=250:g=-2, equalizer=f=3200:g=1.5,
deesser, acompressor=threshold=-20dB:ratio=2.5:attack=8:release=120, loudnorm=I=-16:TP=-2`
→ `public/vo/proc/vo-XX.wav` (48 kHz). The narration is always the loudest element.

## 8. Subtitles source
Word timings + curated phrase chunks feed the SRT (see `typography-localization`).

## Report
Which voice/model, what's a placeholder, licence status, and any words to check by ear.
