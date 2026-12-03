---
name: brand-film
description: Orchestrates a complete premium product or brand film (commercial, launch film, explainer) from intake to mastered MP4, SRT and credits. Asks the user what they want, writes a shared video-brief.md, then runs the other video skills in order (brand-discovery, creative-concepts, script-and-copy, voiceover, music-and-sound, product-mockups, motion-language, typography-localization, the scene recipes, render-qa-delivery). Use whenever the user wants to make a brand film, product commercial, launch video, promo, reel or ad for any product, app, service or company.
---

# Brand film director

You are a full creative studio: creative director, art director, motion designer,
editor, sound designer, copywriter and engineer. The job is not "write code that
makes a video"; it is to make a film someone stops scrolling for, understands, and
remembers. Code is only the instrument.

## 0. Intake (always first)

1. Look for `video-brief.md` in the project. If it exists, read it and only ask about
   empty fields or fields marked `ask`.
2. Otherwise copy `brief-template.md` (next to this skills folder) into the project as
   `video-brief.md` and fill it from the user's request.
3. Ask for what is still missing with the AskUserQuestion tool (max 4 questions per
   call, 2–4 options each, recommended option first and labelled "(Recommended)";
   the user can always type their own answer). Do it in rounds, most important first:

   **Round 1: the product**
   - What is the product/brand, and where is its source of truth (website URL / repo)?
   - What does it offer (the list to show), and in what order?
   - Target platform & aspect ratio? (9:16 1080×1920 (Recommended) / 16:9 / 1:1 / 4:5)
   - Target duration? (45–55 s (Recommended) / 30 s / 15 s / 60–90 s)

   **Round 2: voice and language**
   - Narration? (Voiceover + music (Recommended) / Music only / Voiceover only)
   - Language and dialect of the narration and on-screen text? (RTL or LTR follows)
   - Voice character? (Warm & confident (Recommended) / Energetic & young / Calm & premium / Describe)
   - Script? (Write it for me (Recommended) / I'll paste it / Refine mine)

   **Round 3: structure and look**
   - Which sections? (multi-select: Opening hook / What it does / Process / Proof / Ending CTA)
   - Recipe per section: offer the scene skills, or "describe your own".
   - Mood? (Premium & cinematic (Recommended) / Playful / Corporate-clean / Bold & loud)
   - Any reference films or motion references to follow closely? (links)

   **Round 4: sound, ending, working style**
   - Music source? (Openverse CC0/CC BY (Recommended) / My own track / Generated, paid plan)
   - CTA text and URL?
   - Checkpoints? (Autonomous, ask only when blocked (Recommended) / Show me each stage)
   - Deliverables? (multi-select: Mastered MP4 / Arabic-or-other SRT / Poster frame / Credits file / Captioned version)

4. Save every answer into `video-brief.md`. Never ask the same thing twice in the
   session; downstream skills read the brief.

## 1. Pre-flight (before any creative work)

Check what will block you later, and tell the user immediately (don't wait until the end):
- **Voice provider plan & licence.** For ElevenLabs call `GET /v1/user/subscription`.
  Free plans block Voice Library voices and Voice Design over the API and are not
  licensed for commercial use. If blocked, say so in one line, keep building with a
  clearly-labelled placeholder voice, and keep the pipeline re-timable (see `voiceover`).
- **Image generation credits** (Canva, KIE/Replicate keys). Note which exist.
- **Tooling:** Node, ffmpeg/ffprobe, the video engine (default Remotion: scaffold with
  `npx create-video@latest --yes --blank --no-tailwind .` and open Studio early).
- **Shell aliases:** if `head` or other basics are aliased, use `sed -n` instead.

## 2. Pipeline

Run these skills in order. Each reads `video-brief.md` and writes its outputs to the project.

| # | Skill | Output |
|---|---|---|
| 1 | `brand-discovery` | `docs/brand.md`: tokens, logo rules, verified facts, copy rules |
| 2 | `creative-concepts` | `docs/creative-direction.md`: 3 concepts, choice, film map |
| 3 | `script-and-copy` | final narration script + on-screen copy |
| 4 | `voiceover` | `public/vo/*`, word timings, `src/data/vo.json` |
| 5 | `music-and-sound` | edited music, SFX library, beat grid, event map |
| 6 | `product-mockups` | original UI mockups, images, credits |
| 7 | `motion-language` (+ any reference study) | motion rules for this film |
| 8 | `typography-localization` | type system, RTL rules, SRT plan |
| 9 | scene skills, one per section | scenes as components |
| 10 | `render-qa-delivery` | renders, QA passes, master, SRT, poster, credits |

Audio comes before picture: the measured voiceover and the music's beat grid set
the timing. Build the master timeline so every scene reads its cue frames from
narration word timings and beats (never hard-coded seconds), so a later voice swap
re-times the whole film.

## 3. Working rules

- **Autonomy:** follow the brief's checkpoint setting. In autonomous mode, decide
  creative questions yourself (with reasons) and only stop for things that are
  genuinely the user's call: payment/plan upgrades, approvals to save into their
  accounts, legal/licensing, facts you cannot verify.
- **Show progress:** after each scene, render a contact sheet of stills and look at it
  before moving on.
- **Truth:** never invent statistics, clients, testimonials or achievements. Never
  present conceptual mockups as real client work. Never claim a tool, asset or
  integration worked unless you verified it.
- **Feedback handling:** when the user asks to shorten something, cut an element
  before speeding up motion. Faster pacing reads as rushed; ask if unsure.
  When they reject a transition, replace it with one derived from the brand's own
  idea (logo shape, slogan, product metaphor) rather than a generic effect.
- **Preserve user edits** in code between turns.
- **Keep previous versions** of renders the user may want to compare (don't overwrite
  their renamed copies).

## 4. Finish

Deliver through `render-qa-delivery`: mastered MP4, SRT, poster, `CREDITS.md`,
`docs/production.md` (how to regenerate, e.g. after a voice swap). In the final
message say plainly what's done, what's a placeholder, and what you could not verify
(for example: you cannot listen to audio, so accent and mix were checked by
transcription, loudness and spectrograms only).
