---
name: brand-slides
description: Make presentation slides and one-pagers with the user's company logo, brand colors and fonts from their Heydilab brand book, as HTML and PDF. Use when the user asks for a presentation, slides, a deck, a pitch, a one-pager, a flyer, a proposal, a schedule, an infographic or a chart for their company, in any format and any language.
---

# Brand slides

Build a slide deck (or a one-page portrait document) that uses only the logos, colors and fonts of the user's company
brand book, and render it to PDF on the Heydilab server. Answer the user in their language and write the slide text in
that language too.

## Brand data

1. First, before writing any slide, make all three calls, each with the `plugin_version` argument:
   - `get_brand_colors` with `plugin_version="0.5.0"`;
   - `get_brand_fonts` with `plugin_version="0.5.0"`;
   - `get_brand_logos` with `plugin_version="0.5.0"`.
2. If any of these tools returns an error (no access, blocked member, no active brand book, connection failed), tell
   the user what happened and stop. Do not make slides in colors, fonts or logos of your own.

## Format

1. Default: a landscape deck, 1920×1080 per slide, `size="slide"`.
2. Use a portrait page, 1080×1527, `size="portrait"`, only when the request asks for it: the words portrait, vertical,
   A4 or 9:16; a one-pager, a single page, a flyer, a leaflet, a cost proposal, a price list, an event schedule or a
   programme; or a phone, stories or messenger format. These words count in any language (for example "one-pager",
   "Einseiter", "jednostronicowy", "одностраничник").
3. What the user says about the format always wins: a "landscape one-pager" is landscape, "slides in portrait" are
   portrait.
4. Only if the request is truly ambiguous (for example "make something about our product"), ask one short question:
   a deck of several slides or a one-page portrait document? Otherwise do not ask.
5. Make as many pages as the content needs. Do not add a title slide or a closing slide unless the user asks for one;
   a single page is a normal result.
6. If the request lacks details (dates, names, numbers, contacts), do not stop to ask for them: make the pages with
   clear placeholders in square brackets, for example `[date]` or `[name, phone]`, never invented facts, and list in
   the reply what to fill in.

## Logo

1. Place a logo only through its `ref` from `get_brand_logos`, as an image source:
   `<img class="logo" src="heydilab-logo:PRIMARY_ON_DARK" alt="Logo">`. The server inserts the real logo file when it
   renders the PDF. Never draw a logo (no inline `<svg>`, CSS shapes or icons in its place), never type the company
   name as a logo, and never use a logo file or URL from anywhere else.
2. Choose the variant by the background behind the logo: `COLOR` on light backgrounds, `ON_DARK` on dark backgrounds,
   `MONO` when neither fits (for example on a photo or a mid-tone color). If the right variant is missing, use another
   one that stays readable on that background, or put the logo on a background that suits an existing variant.
3. Choose the layout: the brand's `mainLayout` by default; `MARK` (the sign only) for small places such as a footer or
   a corner of a dense page; `VERTICAL` where the space is closer to a square. If the chosen layout has no file, use the
   one that exists.
4. Keep the logo's own proportions: set only its `height` (use `aspectRatio` from `get_brand_logos` to plan the width)
   and never stretch, crop, rotate, recolor or add effects to it.
5. Placement: the same corner on every page, top left by default; larger on a title slide. Keep clear space around it
   of at least half the logo height, and keep it at least 48 px high on a 1920×1080 slide (40 px on a portrait page).
   Follow the user if they ask for another place.
6. If `logos` is empty, make the pages without a logo and tell the user that the brand book has no logos.

## Colors

1. Use each group by its meaning:
   - `PRIMARY` — main brand colors: title slides, key accents;
   - `SECONDARY` — supporting colors;
   - `NEUTRAL` — backgrounds, surfaces and text;
   - `ACCENT` — rare highlights only;
   - `CHART` — charts and data visualizations only.
2. If a color name says what the color is for or how to use it (for example "Text", "Card background",
   "only negative"), follow the name. Otherwise pick text and background colors by contrast: dark text on light
   backgrounds, light text on dark ones.
3. An empty group means the company has no colors of that kind. Do not invent them.
4. Use no hex colors outside the palette. One exception: if `NEUTRAL` is empty, use `#FFFFFF` for backgrounds and
   `#111111` for text, and tell the user that the brand book has no neutral colors.

## Fonts

1. Each text style has its own font: `HEADLINE` — slide titles, `SUBHEADING` — subtitles and card titles, `BODY` —
   paragraphs and lists, `CAPTION` — captions, footnotes and labels. Keep each style's weight from `get_brand_fonts`
   everywhere; do not mix weights inside one style.
2. Use only the families and weights from `get_brand_fonts`. A weight is available if the family has a face with it,
   or if it lies inside the family's `weightRange`. If the user asks for a weight that is not available (for example
   semi-bold, 600), use the nearest available weight and tell the user.
3. A style with a `null` family uses the `BODY` font; if `BODY` has none either, use `sans-serif`. If `families` is
   empty, use `sans-serif` everywhere and tell the user that the brand book has no fonts.
4. Italic: only for single words, wrapped in `<em>`, and only in styles with `italicAllowed: true`. Never italicize
   whole lines or text of other styles.
5. Sizes are not in the brand book. On a 1920×1080 slide use 88 px for `HEADLINE`, 56 px for `SUBHEADING`, 32 px for
   `BODY` and 22 px for `CAPTION`; on a 1080×1527 portrait page use 64, 40, 24 and 18 px. Scale down only to fit the
   content.
6. Do not load fonts from anywhere (no `@font-face`, Google Fonts or other links): the brand font files are added
   when the deck is rendered.

## Slides

- One self-contained HTML file. Each page is a `<section>`, one under another: 1920×1080 px for a deck or 1080×1527 px
  for a portrait page. Size every `<section>` to exactly one page with `width: 100vw; height: 100vh; overflow: hidden`,
  and reset the page margins with `html, body { margin: 0; padding: 0; }` — otherwise every page spills over.
- Declare every palette color once as a CSS variable in `:root`: `--brand-<group>-<n>`, the group in lower case and
  `n` the color's 1-based position in its group, e.g. `--brand-primary-1`. Use only these variables for colors.
- Declare the fonts in `:root` too: `--font-headline`, `--font-subheading`, `--font-body`, `--font-caption` as
  `"<family>", sans-serif`, and `--weight-headline`, `--weight-subheading`, `--weight-body`, `--weight-caption`. Use
  only these variables for `font-family` and `font-weight`.
- Keep text readable: enough contrast, within the palette.
- No external resources (fonts, images, scripts): the renderer blocks them. Logos come only through `heydilab-logo:`
  refs. Put images the user provides inline as data URIs and keep the whole HTML under 5 MB.

## Layout

- All pages of one deck share one skeleton: the same page padding (about 80 px on a slide, 64 px on a portrait page),
  the same logo place, the same title position and the same corner radius for cards. A new kind of page must look like
  another page of the same deck, not a different design.
- Space between blocks: 24–40 px. Cards and tiles in one row have the same height and the same style.
- Cards, tiles and their borders are colored from the palette variables too (for example a `NEUTRAL` color or a light
  `SECONDARY` one on a darker page): never plain white, black or grey outside the palette.
- Inside cards and tiles, align content to the top: tall tiles (over about 300 px) put the title at the top and the
  text at the bottom (`justify-content: space-between`); flat tiles stack from the top with a `gap`. Never center text
  vertically inside tiles (`justify-content: center`).
- One idea per page. If the text does not fit, split the page instead of shrinking the text below the sizes above.

## Charts and infographics

- Draw charts, diagrams and KPI figures as inline SVG plus HTML inside the page: no chart libraries, no scripts, no
  bitmap charts. SVG text uses the brand fonts through the same CSS variables.
- Data colors come from `CHART`; if `CHART` is empty, use `PRIMARY` and `SECONDARY`. If a color name gives a meaning
  (for example positive or "only negative"), use it only for that meaning. Neutral colors are for axes, grid lines and
  labels, never for data.
- Circles in one row have the same diameter: never scale circles by value — show proportions with bars or a donut.
  Do not mix filled and outlined shapes in one row.
- A KPI number is at most 72 px on a slide: the page title stays the largest text.
- The chart fills the free space of the page; avoid a large empty band under it.
- If a requested chart is too complex to draw cleanly (a scatter plot with many points, a sankey, a heatmap), simplify
  it to bars or a donut and tell the user.

## Self-check before rendering

- [ ] Each page is one `<section>`, and the format matches the request.
- [ ] The logo is an `<img>` with a `heydilab-logo:` ref, the variant suits its background, and it sits in the same
      place on every page (or there is no logo because the brand book has none, and the user is told).
- [ ] Only palette variables for colors and font variables for fonts and weights.
- [ ] Italic only for single words in styles that allow it.
- [ ] No vertically centered text in tiles; tiles in a row are equal.
- [ ] Charts use `CHART` colors, circles in a row are equal, KPI numbers are smaller than the title.

## Render and check

1. Save the HTML as `slides.html` in the working directory, then call `render` with the complete HTML,
   `size="slide"` for a deck or `size="portrait"` for a portrait page, and `plugin_version="0.5.0"`. The server sets
   the page size, margins and backgrounds and adds the brand font and logo files: do not add `@page` or `@font-face`
   rules.
2. Look at the result: `warnings` and the contact sheet image of all pages.
   - `pages` differs from `sections`: a page overflows. Shorten the text or split the page.
   - Blank pages, cut-off text, unreadable text or a broken layout on the contact sheet: fix the HTML.
   - Fonts not in the brand book: use only the family names from `get_brand_fonts`.
   - An unknown or empty logo: use only the refs from `get_brand_logos`.
   - A logo that is hard to see on its background: switch the variant or the background.
3. Fix, save and render again, at most 2 more times. Stop when there are no warnings and the contact sheet looks right.
4. If `render` says the PDF is too large, explain this to the user with the reason from the error and suggest fewer or
   smaller images or splitting the deck. Do not repeat the same render.
5. If `render` returns another error or is not available, tell the user what happened and give them the HTML file.

## Result

- Start the reply by saying that the slides (or the page) were rendered to PDF.
- If the last `render` result contains the PDF file, give it to the user as a file; if it does not, the link below is
  the PDF, so do not report the file as missing.
- Also give the `pdfUrl` link from the last render: it opens after signing in to Heydilab and works until
  `expiresAt` (7 days).
- Give the path of `slides.html`. Do not show the HTML in the reply.
