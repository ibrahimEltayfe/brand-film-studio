---
name: product-mockups
description: Designs original, art-directed product mockups and illustrations for videos: mobile app screens in realistic devices, landing pages with true responsive reflow, business dashboards with believable sample data, e-commerce flows (product, colourway, cart, checkout, order states), custom-product glass compositions, and a consistent illustration style. Uses fictional brands, never real client work. Use when a video needs "app mockups", "website mockup", "dashboard", "store UI", "product visuals" or "illustrations".
---

# Product mockups & illustrations

The mockups are the proof of craft: they must look like real products designed by a
strong product team, not placeholder UI.

## Intake

Read `video-brief.md`, `docs/brand.md`. Ask only what's missing:
- Which product types to show? (multi-select: Mobile app / Website / Dashboard / E-commerce / Custom product / Other)
- For each: fictional brand & domain? (I'll invent fitting ones (Recommended) / Use these names…)
- UI language & direction? (from the brief; RTL mirrors layouts)
- Imagery source? (Canva AI (credit-limited) / Unsplash licence (Recommended fallback) / AI generation / Own photos)
- Show real client screenshots? (No, conceptual only (Recommended) / Yes, with permission)

## Principles
- **Fictional and conceptual.** Invent brands that fit the product's markets; never
  imply real clients; sample data must not look like the brand's own results.
- **The brand's tokens, the product's personality.** Use the brand's palette family,
  radius, shadows and icon library (e.g. Phosphor if the site uses it) so the world is
  coherent; give each fictional product just enough personality.
- **Real hierarchy.** Status bar, nav, a hero card, secondary content, primary action,
  tab bar. Realistic copy in the target language (short, plausible), numbers formatted
  for the locale (Western digits if the brand uses them).
- **Built in code** (React/SVG/CSS) for anything that animates: crisp at any scale and
  every element addressable. Photos only as content inside UI.
- **No real-brand marks** (no Apple logos, no recognisable branded products).

## Recipes (define each as a component with animatable props)

**Mobile app** (e.g. booking/health/service): 520×1126 screen in a device with bezel
(dark gradient frame, side buttons, island), glass reflection. Props: `sheet`, `pick`,
`done`, `pressCard`, so one tap opens a bottom sheet, a slot is picked, a CTA confirms.

**Website**: give every element a desktop rect and a mobile rect; interpolate rects,
font sizes and window size with one progress value `r` (0 desktop → 1 mobile). That's
a real responsive reflow, not a cut. Browser chrome (url pill, generic dots) fades as
the window becomes a phone. Make the desktop window tall enough to fill a 9:16 frame.

**Dashboard**: sidebar, greeting, KPI cards (count-up), a chart that draws in the
reading direction with a week/month toggle that morphs data, an orders table whose
rows push in; one row can expand into the next scene (shared element).

**E-commerce**: product page (hero image, name, price, rating, colour swatches, delivery
note, add-to-cart). Colourways by `hue-rotate` wipe across the image; thumbnail flies
into the cart; one ink shape morphs through order states (in cart → paid → on its way →
delivered ✓).

**Custom product**: frosted-glass modules (map, chat, calendar, analytics, payment,
toggles) snapping around a single "idea" core in CSS 3D (`perspective`,
`preserve-3d`, slow orbit), connected by dashed spectrum lines; soft blurred brand
ribbons behind so the glass reads.

**"Many solutions" grid**: 3×3 tiles that unfold like a paper map (centre, plus,
corners) with folded faces darker; tiles can collapse to dots leaving one "different" idea.

## Imagery workflow
- **Canva `generate-image`** returns a MEDIA id and a small thumbnail; full-size export
  needs the image placed in a design and exported, and saving a design needs the
  user's approval. Credits run out fast: plan 2–4 hero images max.
- **Unsplash** (licence allows commercial use, no attribution needed): search in the
  browser, read `images.unsplash.com/photo-…` ids from the DOM, download `?w=1400&q=85`.
  Record sources in `public/images/CREDITS.md`.
- Check each image in a contact sheet before using it; avoid AI-looking or stock-looking
  shots; keep lighting and palette consistent across the set.

## Illustration direction
Abstract 3D objects, floating geometric structures, layered architecture, connected
nodes, glass/metal where it fits, soft shadows, controlled reflections, depth, subtle
atmosphere, all tied to the brand's illustration style. Avoid random blobs, heavy
gradients, childish 3D, generic "tech" stock.

## QA
Render each mockup still at full resolution: check text shaping, overflow, alignment,
realistic data, and that nothing reads as a real company.
