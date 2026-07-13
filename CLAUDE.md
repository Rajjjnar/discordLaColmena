# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This repo contains a single artifact: `LaColmenaDiscord.css`, a custom Discord client theme ("La Colmena") built on top of **ClearVision v7.0.1** (a popular BetterDiscord/Vencord theme framework by the ClearVision Team). It is not an application — there is no source code, build system, package manager, or test suite. The entire deliverable is one minified CSS file (~87KB, single line) that a user loads into a Discord client mod (BetterDiscord, Vencord, etc.) as a custom theme/QuickCSS.

## File structure

- `LaColmenaDiscord.css` — the complete theme. It has two logical parts even though it's minified onto one line:
  1. **Compiled ClearVision ruleset** (majority of the file): CSS rules targeting Discord's obfuscated/hashed class names (e.g. `.button__201d5`, `.info__2debe`), marked off in blocks by `/*! ClearVision v7.0.1 by ClearVision Team */` comments. These implement ClearVision's UI features (custom scrollbars, button recoloring, channel list styling, badges, etc.) and are generated output — they are tightly coupled to a specific Discord client build's class-name hashes.
  2. **Customization variables block** (`:root{...}` near the end of the file, plus theme-variant blocks for `.theme-light`, `.theme-dark`, `.theme-darker`, `.theme-midnight`): this is where ClearVision's user-facing customizer settings live — brand color, hover color, status colors, fonts, background image/position/size/filter, and the "La Colmena" home-icon override (`--home-icon`). **This is the section intended for hand-editing.**

## Working with this file

- There is no build/lint/test tooling — do not invent npm scripts, package.json, or CI config for this repo unless explicitly asked.
- To rebrand colors, fonts, or background/home-icon assets, edit the CSS custom properties inside the `:root{...}` block (search for `--main-color`, `--hover-color`, `--background-image`, `--home-icon`, etc.) rather than touching the compiled ruleset above it.
- Avoid modifying the hashed selectors (anything with a `__XXXXX` suffix, e.g. `button__201d5`) unless you're intentionally patching ClearVision output for a specific Discord version — these hashes change whenever Discord ships a client update, so edits here are inherently fragile and version-specific.
- The file is minified/single-line by design (this is how ClearVision's customizer exports themes). Don't reformat/pretty-print the whole file as part of an unrelated change — it makes diffs unreviewable. If you need to inspect a section, use `grep -o` on the relevant selector or variable name rather than reading the whole file at once.
- There are no external `@import`s; all styling is self-contained in this one file.
