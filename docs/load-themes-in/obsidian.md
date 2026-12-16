# Loading Themes in Obsidian

Obsidian themes are a folder with a `manifest.json` and a `theme.css`. One
`theme.css` carries both the light and dark variants, so there is a single
theme to install.

## Install a Theme

1. Copy the theme folder into your vault's themes directory. Obsidian expects
   the folder name to match the `name` in `manifest.json`:

   ```sh
   mkdir -p "<vault>/.obsidian/themes/<Theme Name>"
   cp obsidian/<theme-name>/manifest.json obsidian/<theme-name>/theme.css "<vault>/.obsidian/themes/<Theme Name>/"
   ```

   For example, to install Future Earth:

   ```sh
   mkdir -p "<vault>/.obsidian/themes/Future Earth"
   cp obsidian/future-earth/manifest.json obsidian/future-earth/theme.css "<vault>/.obsidian/themes/Future Earth/"
   ```

   `.obsidian` is a hidden folder at the root of your vault. Themes are per
   vault, so repeat this for each vault you want themed.

2. Open Obsidian and go to **Settings** > **Appearance**.

3. Under **Themes**, pick **Future Earth**. If it isn't listed, click the
   reload icon next to **Manage**.

## Switch Between Light and Dark Variants

In **Settings** > **Appearance**, set **Base color scheme**:

- **Adapt to system** follows your OS light/dark setting
- **Light** or **Dark** pins one variant

## Accent Color

Future Earth sets its own accent (yellow in dark, blue in light). If you pick
an **Accent color** in **Settings** > **Appearance**, Obsidian uses yours
instead. Clear it to get the theme's accent back.

The accent only colors interface controls: toggles, checkboxes, buttons and
sliders. Headings, links and tags keep the Future Earth palette whatever
accent you pick. In dark mode the headings use the same yellow as the
theme's accent, so they can look like the accent, but they don't change
with it.

## Translucent Window

On macOS, **Settings** > **Appearance** > **Advanced** > **Translucent window**
makes the sidebars, ribbon and tab headers transparent, so the system blur
shows through instead of the theme's colors. Future Earth keeps that blur in
dark mode only. In light mode the theme paints its own colors back over it,
because the blur over a dark wallpaper turns the sidebar a muted gray. The
setting is per vault, and Obsidian may need a full restart (Cmd+Q) before it
takes effect.

## Updating

Copy the two files over the old ones, then reload the theme from
**Settings** > **Appearance** or restart Obsidian.
