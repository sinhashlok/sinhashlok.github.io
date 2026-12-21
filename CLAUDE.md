# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Shlok Sinha's personal portfolio: a single static page served by GitHub Pages from the `sinhashlok/sinhashlok.github.io` repository, live at https://sinhashlok.github.io/. Pushing to `main` publishes it.

There is no build step, package manager, linter or test suite. To preview locally:

```bash
python3 -m http.server 8000
```

## Structure

Everything is in `index.html`: the CSS in one minified `<style>` block, the markup, and three small inline scripts. There are no external stylesheets, scripts or fonts; `favicon.png` and `preview.png` (the social share image) are the only assets. The hero illustration is a large inline SVG (one very long line); leave it alone unless the art itself is changing.

Things that span more than one place in the file:

- **Section ids** (`home`, `about`, `experience`, `blog`, `contact`) are targets of the nav links and the hero buttons (plain `href="#…"` anchors).
- **Light/dark theme**: the `<script>` in `<head>` sets `data-theme` on `<html>` from the saved choice (`localStorage` key `shlok-theme`) or the system setting, before the page paints; the script inside `<nav>` wires up the two toggle buttons. Colors are CSS variables in `:root`, overridden under `[data-theme="dark"]` in the second half of the `<style>` block. A new component with a hard-coded color needs a matching dark rule there.
- **Responsive rules** are collected in `@media` queries in the `<style>` block (1030px, 840px, 460px, then 840px, 420px and 345px for the nav tools), so a new grid or padded component needs its override there.
- **`.fade-in`** is only a leftover class name: it has no CSS and no script, so content is always visible.
- The footer year is set by the last inline script.

## Editing content

The same facts are repeated, so change them together:

- Experience length ("2+ years") appears in the `og:description` and `twitter:description` meta tags, the hero text and the About text.
- The headline numbers in the Experience stats row (40+ pipelines, 78%, 50+, 20+) repeat figures from the Accordion bullets.
- "Open to work" is expressed by the nav badge, the `og:description` meta tag, the About text and the contact box.
- The job title appears in `<title>`, the meta tags and the hero eyebrow.

"Download CV" links to a Google Drive file, so updating the CV does not normally involve this repository. Blog cards are hand-written links to Substack and Medium posts, listed newest first.

The `og:image` and `twitter:image` URLs must be absolute and match the site root (`https://sinhashlok.github.io/preview.png`).
