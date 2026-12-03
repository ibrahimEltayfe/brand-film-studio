# Video brief

<!--
The single source of truth for one video. The `brand-film` skill fills it in
during intake and saves it as `video-brief.md` in the video project. Every other
skill reads it first and only asks about fields that are still empty.
Leave a field as `ask` to be asked, `default` to accept the skill's default,
or `skip` to drop that part.
-->

## 1. Product
- **Name (as it must appear on screen):**
- **Name in other script/language (if any):**
- **Website / source of truth:** (URL, and local source-code path if available)
- **Slogan / tagline (exact text):**
- **Main message (one sentence):**
- **What it offers (list, in the order to show them):**
  1.
  2.
  3.
- **Positioning (what makes it different, in plain words):**
- **Audience:**
- **Verified facts allowed on screen:** (only numbers you can show a source for; the skills verify them)
- **Things that must NOT appear:** (competitor names, prices, client names, etc.)

## 2. Format
- **Platform(s):** (Reels / TikTok / Shorts / YouTube / LinkedIn / website hero / TV)
- **Aspect ratio & resolution:** (default 1080×1920, 9:16)
- **Frame rate:** (default 30)
- **Target duration:** (default 45–55 s)
- **Hard limits:** (e.g. hook must land in first 2 s; opening ≤ 8 s)

## 3. Language & voice
- **Language(s) on screen:**
- **Direction:** (LTR / RTL)
- **Narration language & dialect:**
- **Narration:** (yes / no / music-only)
- **Voice provider:** (default ElevenLabs)
- **Voice character:** (gender, age, energy, warmth, accent; what to avoid)
- **Script:** (paste it, or `write` to have it written)
- **Exact lines that must be spoken word-for-word:**

## 4. Look & feel
- **Mood words (3–6):**
- **References:** (links to films, motion references, prompts; what to take from each)
- **Brand assets:** (logo files, colours, fonts, or `extract from website`)
- **Real screenshots/client work allowed?:** (default: no, original conceptual mockups only)
- **Image sources allowed:** (Canva / AI generation / Unsplash / own photos)

## 5. Structure (pick a recipe per section, or `skip`)
| Section | Recipe skill | Notes |
|---|---|---|
| Opening / hook | `scene-opening-constellations` or describe your own | |
| What it does | `scene-capabilities-continuous-take` | |
| How it works / process | `scene-process-pill-switch` | |
| Why it / proof | `scene-proof-transformer` | |
| Ending / CTA | `scene-ending-ribbon-reveal` | |

## 6. Sound
- **Music:** (licensed source: Openverse CC0/CC BY, your own track, Eleven Music on a paid plan…)
- **Music mood:**
- **SFX sources:** (default SoundCN Kenney CC0 + Openverse CC0)
- **Sonic logo / signature:** (yes / no / describe)
- **Loudness target:** (default −14 LUFS integrated, ≤ −1 dBTP)

## 7. Ending
- **CTA text:**
- **URL / handle:**
- **Final line (spoken / on screen):**

## 8. Deliverables & working style
- **Files:** (MP4 master, SRT, poster frame, credits, captioned version…)
- **Burned-in captions?:** (default no; SRT sidecar)
- **Checkpoints:** (`autonomous` = only ask when blocked; `per-stage` = show concepts, script, stills before moving on)
- **Engine:** (default Remotion; After Effects / other if specified)
