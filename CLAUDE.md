# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file static website for **M. Salim Girach — Consulting Structural Engineers, Karachi**. The entire site (CSS, HTML, JS) lives in `salim-girach-structural.html`. `PROFIEL.pdf` is the engineer's profile/CV that the site content is derived from — treat it as the source of truth for biographical facts, project lists, and contact details.

There is no build system, package manager, linter, or test suite. To preview changes, open the HTML file directly in a browser (`start salim-girach-structural.html` in PowerShell).

## Structure of the HTML file

Everything is inline in one file, in this order:

- `<style>` block in `<head>` — all styling. Design tokens are CSS variables on `:root` (`--vellum`, `--ink`, `--steel`, `--red`, `--frame`, plus font families). Use these variables rather than hard-coded colors.
- Fixed "drawing-sheet frame" chrome (`.sheet-frame`, `.tick` labels) that mimics an engineering drawing border.
- Content sections, each with an id used by the nav: `#top` (hero), `#principal`, `#capabilities`, `#projects`, `#schedule`, `#contact`.
- A single inline `<script>` at the bottom implementing scroll-reveal via IntersectionObserver on `.reveal` elements.

## Design conventions

The visual concept is an engineering drawing sheet: sections are labeled like drawing sheets (`SHT S-00` … `S-05`) via `.sheetlabel`, separated by dimension-line dividers (`.dim`), and the projects table is styled as "SCHEDULE A". When adding sections or projects, keep this numbering scheme consistent (sheet numbers, `P-xx` project ids, `A-xx` schedule refs).

Fonts are Google Fonts (Big Shoulders / IBM Plex Sans / IBM Plex Mono) loaded in `<head>`.

Accessibility patterns already in place and worth preserving: `prefers-reduced-motion` handling (both in CSS and the reveal script), `aria-hidden` on decorative elements, `aria-label`/`role="img"` on the decorative project SVGs.
