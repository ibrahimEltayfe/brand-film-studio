# My video skills

A reusable, product-agnostic skill set for premium product/brand films (commercials,
launch films, explainers, reels) built with Claude Code. Every skill **asks you what
you want** before it starts (only what isn't already answered), with recommended
defaults, so the same set works for any product, language and format.

## Install

Pick one:

```bash
# for every project on this machine
mkdir -p ~/.claude/skills && cp -R ~/Downloads/my-video-skills/* ~/.claude/skills/

# or for one video project only
mkdir -p .claude/skills && cp -R ~/Downloads/my-video-skills/* .claude/skills/
```

Then start a session in an empty folder and say something like
"make a brand film for <product>" or run `/brand-film`.

## How it works

1. **`brand-film`** (the director) asks you questions in short rounds (product,
   format, voice, structure, sound, ending, working style) and saves the answers in
   `video-brief.md` (template: `brief-template.md`).
2. It runs the other skills in order. Each one reads the brief and only asks about
   what's still missing, so you're never asked twice.
3. Audio drives timing: narration words and music beats set every cue, so changing
   the voice later re-times the whole film automatically.
4. Each scene is checked with contact sheets before the next starts; the end of the
   pipeline renders, masters and delivers MP4 + SRT + poster + credits.

You can also use any skill on its own (e.g. only `voiceover`, or only the process
scene for a different video).

## The skills

| Skill | What it does | From your original prompt |
|---|---|---|
| `brand-film` | Intake, brief, pipeline, working rules | Role + "Final creative objective" |
| `brand-discovery` | Live-site inspection, tokens, logo rules, verified facts | 1 Project info · 2 Understand the brand |
| `creative-concepts` | 3 concepts → evaluation → choice → film map | 3 Creative direction · 5 Storytelling |
| `script-and-copy` | Narration script per scene, on-screen copy rules | Suggested script · 9 short phrases |
| `voiceover` | Plan/licence check, auditions, TTS, STT word checks, placement | 6 Voice-over |
| `music-and-sound` | Licensed music on a beat grid, SFX library, mix, master | 8 Sound design & music |
| `product-mockups` | Original app/web/dashboard/store/custom mockups, imagery | 4 Original mockups & illustrations |
| `motion-language` | Studying motion references, transition & camera rules | 7 Motion design · motion reference study |
| `typography-localization` | Type system, Arabic/RTL checklist, kinetic type, SRT | 9 Typography & Arabic quality |
| `scene-opening-constellations` | Flashlight, stars, constellations, logo reveal | 5 Opening |
| `scene-capabilities-continuous-take` | Offerings as one continuous morphing take | 5 Capabilities |
| `scene-process-pill-switch` | Steps as a pixel panorama pill switch with a glass lens | 5 Process |
| `scene-proof-transformer` | Verified facts + idea → product slot | 5 Difference · idea-to-product |
| `scene-ending-ribbon-reveal` | Invitation line, ribbon of works, brand reveal, CTA | 5 Ending |
| `render-qa-delivery` | Specs, QA loop, final render, master, deliverables, rules | Technical requirements · 12 Non-negotiable rules |

## Customising

- **Change a default:** edit the "Intake" list in that skill (the first option marked
  "(Recommended)" is what you get if you just accept).
- **Skip a section:** answer `skip` for it in the brief.
- **Your own scene idea:** copy any `scene-*` folder, rename it, rewrite Intake /
  Design / Timing / Implementation / QA, and reference it in the brief's structure table.
- **Different engine:** set `Engine` in the brief; the creative and audio skills are
  engine-agnostic, the implementation notes default to Remotion.

## Lessons baked in
- Verify every number on the live source (briefs and code go stale).
- Check the voice provider's plan first; free tiers can block regional voices and
  commercial use; build with a labelled placeholder that re-times on swap.
- To shorten, cut an element; don't speed up the pacing.
- Replace generic reveals (glowing balls, flashes) with transitions built from the
  brand's own idea.
- Small thumbnails mislead; confirm text/occlusion at full resolution.
- Respect API rate limits and bot protection; never bypass them.
# brand-film-studio
