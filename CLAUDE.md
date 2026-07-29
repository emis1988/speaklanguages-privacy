# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This repo hosts the public Privacy Policy page for the **SpeakLanguages** iOS app. It is a single static HTML file with no build system, dependencies, or backend — meant to be served as-is (e.g. via GitHub Pages) at a URL linked from the App Store listing.

## Structure

- `index.html` — the entire site. Self-contained: inline `<style>` and inline `<script>`, no external assets, frameworks, or build step.

## Development workflow

There is no build, lint, or test tooling — it's plain HTML/CSS/JS. To preview changes, open `index.html` directly in a browser or serve the directory with any static file server (e.g. `python3 -m http.server`).

## Content architecture

The page implements bilingual (Italian/English) content as a single HTML document with client-side language toggling, not two separate pages:

- Two parallel content blocks, `#lang-it` and `#lang-en`, each containing the full policy text in one language. They live side by side in the DOM.
- `.lang-section` divs are hidden by default; `.lang-section.visible` shows one. Italian is the default active language.
- The `switchLang(lang)` function (bottom of the file, inline `<script>`) toggles the `visible`/`active` classes on the section and the corresponding `.lang-btn` link in the header.
- **When editing policy content, the Italian and English blocks must be updated together** and kept structurally parallel (same section numbers, same order, same set of `.card`/`.highlight`/table elements) so the two languages stay in sync.

## Conventions

- Sections are numbered (`1.` through `10.`) and duplicated identically across both language blocks — preserve numbering when adding/removing a section.
- Data points about third-party services (Groq, OpenAI, Apple StoreKit) are listed in both a descriptive `.card` and a summary table in section 3 ("Servizi terzi utilizzati" / "Third-Party Services") — update both when a service changes.
- The `.meta` line in the header (`Ultimo aggiornamento` / last-updated date) should be bumped whenever policy content changes.
- Styling uses a fixed dark color palette defined inline (no CSS variables/theme system) — reuse the existing color values (e.g. `#c8a96e` gold accent, `#7bc59a`/`#c8a96e`/`#7ea7d8`/`#e87c4e` status dots) rather than introducing new colors.
