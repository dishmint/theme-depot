# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Theme Depot is a collection of custom color themes for terminal emulators and other applications. Themes are organized by application, with each theme having light and dark variants.

## Repository Structure

- `<app>/<theme-name>/` — Theme files per application (e.g., `ghostty/<theme-name>/`)
- `docs/load-themes-in/` — Per-application installation guides

## Theme File Formats

### Xcode

XML plist files (`.xccolortheme`) following Apple's `DVTFontAndColorTheme` schema. Each theme defines:
- Syntax colors (`DVTSourceTextSyntaxColors`) — RGBA values in `"R G B A"` format (0–1 range)
- Syntax fonts (`DVTSourceTextSyntaxFonts`) — `"FontName - Size"` format
- Editor chrome — background, selection, cursor, line highlight, scrollbar markers, invisibles
- Console colors — debugger input/output, prompt, background, cursor
- Markup colors — headings, links, code, emphasis

Light and dark variants follow the palette's design principles: dark mode uses color distinctions, light mode uses font weight distinctions (bold for functions, semibold for types) with minimal color.

#### Xcode 27 workspace themes

JSON files (`.xcworkspacecolortheme`) exported by Xcode 27's **Settings > Appearance** panel. Each has `fileVersion` and a `recipe`:
- `colorScheme` — `"light"` or `"dark"`
- `background.customColor` — editor and workspace background
- `palette.primary` / `palette.secondary` — the Foreground and Background palette swatches every derived color is generated from
- `palette.colorOverrides` — per-token colors locked against the palette. Keys mirror the Appearance rows: `plainText`, `comment`, `commentEmphasized`, `markdown`, `markdownEmphasized`, `keyword`, `keyword.attribute`, `string`, `string.regex`, `number`, `number.character`, `link`, `preprocessor`, `preprocessor.macro`, `preprocessor.macroSystem`, `typeDeclaration`, `memberDeclaration`, `projectType.class`, `projectType.type`, `projectMember.function`, `projectMember.constant`, `projectMember.variable`, `otherType.class`, `otherType.type`, `otherMember.function`, `otherMember.constant`, `otherMember.variable`, `selectedTextBackgroundColor`, `insertionPointColor`, `currentLineHighlight`, `invisibles`, `diffAddition`, `diffDeletion`, `debugger`

Colors are OKLCH in the P3 gamut: `{"lightness": {"exact": L}, "chroma": {"exact": C}, "hue": {"radians": h}, "opacity": 1, "gamut": "P3"}`. Convert from hex via sRGB → OKLab → OKLCH. Fonts are not part of the recipe; Xcode 27 stores them separately.

The `.xcworkspacecolortheme` and `.xccolortheme` files carry the same palette. When changing a color, update both formats.

### Ghostty

Plain-text config files (no extension) using `key = value` syntax. Each theme defines:
- 16-color ANSI palette (`palette = 0=#HEX` through `palette = 15=#HEX`)
- `background`, `foreground`, `cursor-color`, `cursor-text`, `selection-background`, `selection-foreground`

Light and dark variants share the same palette structure but swap background/foreground and adjust color intensity for readability on each background.

### Obsidian

A theme folder with `manifest.json` (`name`, `version`, `minAppVersion`, `author`) and `theme.css`. Unlike the other apps, one `theme.css` holds both variants: dark under `.theme-dark`, light under `.theme-light`. It sets Obsidian's CSS variables (`--background-*`, `--text-*`, `--color-*` and `--color-*-rgb`, `--h1-color`…, `--link-*`, `--tag-*`, `--code-*`, `--graph-*`) and sets the accent through `--accent-h/s/l` so the user's own accent setting still wins. The installed folder name must match the manifest `name` ("Future Earth").

## Adding a New Theme

1. Create `<app>/<theme-name>/<theme-name>-dark` and `<theme-name>-light`
2. Add an installation guide at `docs/load-themes-in/<app>.md` if the app isn't covered yet
3. List the theme in `README.md` under **Themes**

## Adding a New Application

1. Create a new top-level directory named after the application (e.g., `ghostty/`)
2. Add theme files following that application's config format
3. Add a corresponding doc in `docs/load-themes-in/`
