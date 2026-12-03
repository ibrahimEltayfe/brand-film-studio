---
name: music-and-sound
description: Builds the full sound system of a video with licensed sources: finds and analyses music (tempo, beat grid, bar phase, energy curve), edits it on the beat grid (first beat on the hero moment, splice into the real outro), sources SFX from SoundCN (Kenney CC0) and Openverse/Freesound CC0, tunes tonal SFX to the music key, pre-pans them, maps one sound per visual event, ducks music under narration and masters to −14 LUFS / −1 dBTP. Use for "add music", "sound design", "SFX", "mix", "loudness", "sonic logo".
---

# Music & sound

## Intake

Read `video-brief.md`. Ask only what's missing:
- Music source? (Openverse CC0/CC BY (Recommended) / My own licensed track / Eleven Music, paid plan only / None)
- Mood? (Modern, subtle electronic, controlled bass, elegant percussion, rising energy (Recommended) / Cinematic orchestral / Upbeat pop / Lo-fi)
- Sonic logo? (Yes, tuned to the music (Recommended) / No)
- SFX density? (One per meaningful event (Recommended) / Minimal / Rich foley)
- Loudness target? (−14 LUFS, ≤ −1 dBTP (Recommended) / −16 LUFS / broadcast −23)

## Licensing rules
- Commercial use only: CC0, CC BY (credit required), or the user's licence. Exclude NC, ND
  and SA (SA can bind the whole film). Record every source in `CREDITS.md`.
- SoundCN: prefer Kenney packs (CC0). Skip folders that look ripped from games even if
  labelled CC0.
- Generated audio (Eleven Music/SFX) is commercial only on paid plans; KIE-resold
  models are drafts only.
- Openverse anonymous API: `page_size ≤ 20`, ~1 request every few seconds; on
  429/Cloudflare challenge **wait, don't bypass**. Use `license_type=commercial,modification`.

## 1. Find & analyse music
- Search several moods; shortlist 10–20 tracks of 40–400 s; download each into its own folder.
- You cannot listen, so measure (Python venv with librosa, run with `python -I`):
  tempo, median spectral centroid (harshness), percussive share (subtle vs pounding),
  energy per 5 s (does it build?), first beat time, vocal presence (avoid vocals under VO),
  spectrogram images to *see* structure (intro → beat entry → build → breakdown → outro).
- Choose by structure + measurements; give the user the shortlist to listen to.

## 2. Edit on the beat grid
- Fit the grid: `beat(n) = B0 + n·60/BPM`; verify with onset peaks near predicted beats.
- Place the track so its **first strong beat lands on the film's hero moment** (logo
  reveal / light opening). `trackStart = B0 - heroFrame/fps`.
- Ending: splice from the body into the track's real outro on beats of the **same bar
  phase** (index mod 4), 150 ms equal-power crossfade (`acrossfade c1=qsin c2=qsin`),
  so drums stop just before the final logo and the ambient tail carries the reveal.
- Export one `public/audio/music-edit.wav` (48 kHz).

## 3. SFX library
- Download only what you'll use. Profile each (duration, f0, centroid, attack/decay) so
  choices are deliberate.
- Peak-normalise to −1 dBFS; tune tonal sounds to the music key (`asetrate` ratio =
  target note / measured f0); make pan variants L/C/R (engines like Remotion can't pan):
  `pan=stereo|c0=cos(a)*c0|c1=sin(a)*c0`, a = (p+1)·π/4.
- Write a manifest of available files; at runtime fall back to the centre variant.

## 4. Event map (one sound per visual event)
Read cue frames from the scenes' timing data (never re-type numbers). Guidance:
- Discovery moments (stars/elements appearing): delicate tuned glass/pluck, arpeggiated
  by screen height, panned by x, ≤ 2 per frame.
- Connections/completions: soft tonal swell in key.
- UI: real clicks for clicks, toggles for toggles, drops/plucks for pops, paper/card
  slides for unfolds and text slides, glass impacts for glass, rolling for blinds/scroll.
- Transitions: a **different** sound per transition type (rise, fall, air, deep
  pass-by whoosh panned with the motion, liquid for stretch/pinch). Never the same whoosh twice.
- Sonic signature: tie it to the logo's anatomy (e.g. one note per logo element, then a
  soft sub + bell on the key moment); reuse it at the start and end reveal.
- Pixel/retro scenes: 8-bit tones fit.

## 5. Mix
- Narration processed to ~−16/−17 LUFS per line (see `voiceover`), always on top.
- Music base level per section (rises with the story), multiplied by a smoothed duck
  (≈ −8 dB) wherever any narration is active (±4 frames attack, ±8 release).
- Music fades in from the first frame and out over the last ~1.3 s.
- Use J/L cuts; avoid silence gaps; no abrupt music changes.

## 6. Master (after the final render)
Two-pass `loudnorm` to I=−14, TP=−1.5 with a limiter before and after, remux with the
video copied (`-c:v copy`), verify with `ebur128=peak=true` (I ≈ −14, peak ≤ −1).
In zsh brace variables in filter strings (`${OFF}`), or `$OFF:l…` is read as a modifier.

## Report
Track + licence + attribution line, what was measured vs listened, master numbers.
