# Changelog

All notable changes to the Heydilab plugin. Versions follow [Semantic Versioning](https://semver.org/).

## 0.5.0 — 2026-11-27

- Your logo on every page: `brand-slides` reads the logos of your brand book with the new `get_brand_logos` tool and
  picks the version for the background (color for light, on-dark for dark, mono when neither fits) and the brand's
  main layout, or the sign alone for small places. The server inserts the real logo file into the PDF; the skill never
  draws a logo or types the company name instead of it.
- Format by request: a landscape deck by default, a portrait page for one-pagers, flyers, proposals, schedules and
  phone formats, in any language; one short question only when the request is truly ambiguous. No title or closing
  slide unless you ask for one.
- One consistent layout for all pages, and charts and infographics drawn as inline SVG in your chart colors.

## 0.4.1 — 2026-11-26

- Colors in a group no longer have a rank: the order in a group means nothing, and there is no "main" color. Each
  color is used by its group and its name.

## 0.4.0 — 2026-11-26

- Setup instructions for Claude Desktop, claude.ai (Pro / Max and Team / Enterprise) and Claude Code.
- First public release via the Heydilab Claude marketplace and GitHub Releases ZIP archive.

## 0.3.0 — 2026-11-24

- `brand-slides` renders the deck to PDF with the new `render` tool: the server sets the page size, adds your brand
  font files and returns a contact sheet of all pages, so the skill checks the layout and fixes overflow before
  giving you the result.
- You get the PDF as a file in the chat, plus a link that works for 7 days after signing in to Heydilab.
- One-pagers: ask for a one-pager and the skill makes a single 1080×1527 portrait page.

## 0.2.0 — 2026-11-24

- `brand-slides` now uses your brand fonts: it reads the font families, weights and four text styles (headline,
  subheading, body, caption) with the new `get_brand_fonts` tool and uses only weights that exist in your font files.
- Colors in a group are used by priority (the first one is the main one), and a color name that says how to use the
  color (for example "Text" or "only negative") is followed.

## 0.1.1 — 2026-11-23

- Sign in with your Heydilab account instead of an access token: run `/mcp`, choose `heydilab`, sign in with Google
  in the browser and pick your company. `HEYDILAB_MCP_TOKEN` is no longer used.
- The default server address is now `http://localhost:5173/mcp`.

## 0.1.0 — 2026-11-19

- New skill `brand-slides`: a 16:9 slide deck in your brand colors only.
- Connection to the Heydilab MCP server through `HEYDILAB_MCP_URL` and `HEYDILAB_MCP_TOKEN`.
