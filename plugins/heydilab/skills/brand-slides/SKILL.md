---
name: brand-slides
description: Make presentation slides in the user's company brand colors and fonts from their Heydilab brand book, as HTML and PDF. Use when the user asks for a presentation, slides, a deck, a pitch or a one-pager for their company, in any format.
---

# Brand slides

Build a slide deck (or a one-page portrait document) that uses only the colors and fonts of the user's company brand
book, and render it to PDF on the Heydilab server. Answer the user in their language.

## Brand data

1. First, before writing any slide, make both calls, each with the `plugin_version` argument:
   - `get_brand_colors` with `plugin_version="0.4.0"`;
   - `get_brand_fonts` with `plugin_version="0.4.0"`.
2. If either tool returns an error (no access, blocked member, no active brand book, connection failed), tell the user
   what happened and stop. Do not make slides in colors or fonts of your own.

## Colors

1. Use each group by its meaning:
   - `PRIMARY` — main brand colors: title slides, key accents;
   - `SECONDARY` — supporting colors;
   - `NEUTRAL` — backgrounds, surfaces and text;
   - `ACCENT` — rare highlights only;
   - `CHART` — charts and data visualizations only.
2. Colors in a group are ordered by priority: the first one is the main one.
3. If a color name says what the color is for or how to use it (for example "Text", "Card background",
   "only negative"), follow the name. Otherwise pick text and background colors by contrast: dark text on light
   backgrounds, light text on dark ones.
4. An empty group means the company has no colors of that kind. Do not invent them.
5. Use no hex colors outside the palette. One exception: if `NEUTRAL` is empty, use `#FFFFFF` for backgrounds and
   `#111111` for text, and tell the user that the brand book has no neutral colors.

## Fonts

1. Each text style has its own font: `HEADLINE` — slide titles, `SUBHEADING` — subtitles and card titles, `BODY` —
   paragraphs and lists, `CAPTION` — captions, footnotes and labels.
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

- One self-contained HTML file. Each page is a `<section>`, one under another: 1920×1080 px (16:9) for a deck, or
  1080×1527 px for a one-pager (a portrait page: use it when the user asks for a one-pager, a flyer or a single
  vertical page). Size every `<section>` to exactly one page with `width: 100vw; height: 100vh; overflow: hidden`,
  and reset the page margins with `html, body { margin: 0; padding: 0; }` — otherwise every page spills over.
- Declare every palette color once as a CSS variable in `:root`: `--brand-<group>-<n>`, the group in lower case and
  `n` the color's 1-based position in its group, e.g. `--brand-primary-1`. Use only these variables for colors.
- Declare the fonts in `:root` too: `--font-headline`, `--font-subheading`, `--font-body`, `--font-caption` as
  `"<family>", sans-serif`, and `--weight-headline`, `--weight-subheading`, `--weight-body`, `--weight-caption`. Use
  only these variables for `font-family` and `font-weight`.
- Keep text readable: enough contrast, within the palette.
- No external resources (fonts, images, scripts): the renderer blocks them. Put images the user provides inline as
  data URIs and keep the whole HTML under 5 MB.

## Render and check

1. Save the HTML as `slides.html` in the working directory, then call `render` with the complete HTML,
   `size="slide"` for a deck or `size="portrait"` for a one-pager, and `plugin_version="0.4.0"`. The server sets the
   page size, margins and backgrounds and adds the brand font files: do not add `@page` or `@font-face` rules.
2. Look at the result: `warnings` and the contact sheet image of all pages.
   - `pages` differs from `sections`: a page overflows. Shorten the text or split the page.
   - Blank pages, cut-off text, unreadable text or a broken layout on the contact sheet: fix the HTML.
   - Fonts not in the brand book: use only the family names from `get_brand_fonts`.
3. Fix, save and render again, at most 2 more times. Stop when there are no warnings and the contact sheet looks right.
4. If `render` says the PDF is too large, explain this to the user with the reason from the error and suggest fewer or
   smaller images or splitting the deck. Do not repeat the same render.
5. If `render` returns another error or is not available, tell the user what happened and give them the HTML file.

## Result

- If the last `render` result contains the PDF file, give it to the user as a file.
- Also give the `pdfUrl` link from the last render: it opens after signing in to Heydilab and works until
  `expiresAt` (7 days).
- Give the path of `slides.html`. Do not show the HTML in the reply.
