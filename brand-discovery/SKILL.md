---
name: brand-discovery
description: Understands a brand before any design work. Inspects the live website (and its source code if available) to extract design tokens, logo rules, typography, radius/shadow/motion styles, tone of voice, positioning and verified facts, and writes docs/brand.md. Use at the start of any brand film, product video, ad or branded design, or when the user says "understand the brand", "extract the design tokens", "use our brand".
---

# Brand discovery

The website (or whatever the user names) is the **source of truth**. The film may be
far more expressive than the site, but every colour, font, logo use and claim must
trace back to it.

## Intake

Read `video-brief.md` first. Ask (AskUserQuestion) only for what is missing:
- Website URL? Local source-code path? (source code gives exact tokens)
- Brand guidelines / logo files to use? (Use files from the site (Recommended) / I'll provide / Extract from screenshots)
- Which language version of the site is primary? (for tone and copy)
- Facts we may show (numbers, platforms, years)? They will be verified, not trusted.

## Steps

1. **Browse the live site** (built-in browser). Read the home page text in full
   (`get_page_text`), take screenshots of the hero and key sections, note scroll
   reveals (content may be hidden until scrolled; rely on source or text extraction).
2. **Read the source** if available: theme/tokens file (CSS variables, Tailwind
   `@theme`), site config (name, slogan, description), content/i18n files (copy,
   process steps, facts), logo components/geometry, decision logs.
3. **Extract tokens** into a table: colours (primary, accent, surfaces, ink/text,
   borders, semantic), gradients (and where the brand allows them), fonts per
   script with weights, radius scale, shadow style, easing curves and durations,
   spacing feel, icon library (use the same one in mockups), photo treatment.
4. **Logo:** find the official vector files. Record viewBox/proportions, colour
   versions (on light / on dark), clear-space, whether it may be mirrored (usually
   never, even in RTL), and its meaning if documented (this often becomes the film's
   central idea). If the site animates its logo, record that animation: reusing it in
   the film is authentic.
5. **Tone & copy rules:** dialect/formality, punctuation habits, banned phrasing
   (some brands ban em/en dashes, diacritics, "not just X… we Y" patterns, hype words).
   Copy key phrases verbatim (e.g. a "why us" list, process step names, CTA text).
6. **Verify facts.** Check every number on the **live** page today. Source code and
   old decks go stale (a "15+" in a brief can be "12" on the site). Record each fact
   with its exact on-site wording and the date checked. Unverifiable = not shown.
7. **Imagery & illustration style:** describe it (e.g. "frosted lavender glass objects
   with spectrum ribbons") so new visuals stay consistent.
8. **Positioning:** one paragraph in plain words: what they do, for whom, how they're different.

## Output: `docs/brand.md`

```
## Tokens        (table: name · value · use in the film)
## Typography    (fonts per script, weights, line-heights, numerals)
## Logo          (files, proportions, versions, never-do list, meaning, site animation)
## Motion        (site easings/durations; RTL mirroring rules)
## Voice & copy  (tone, dialect, banned patterns, verbatim phrases)
## Verified facts (fact · exact wording · URL · date)
## Imagery style
## Positioning
```

Also copy the logo SVGs and any logo geometry into the video project (e.g.
`public/brand/`, `src/brand/`) so the film uses the real artwork, never a redraw.

## Rules
- Inspect; don't assume. If the site and the brief disagree, the site wins; tell the user.
- Brand gradients are often "accent only": respect usage rules in the film.
- Avoid introducing colours outside the palette unless the user asks (e.g. an amber
  sparkle requested in a scene is fine; note it as an exception).
