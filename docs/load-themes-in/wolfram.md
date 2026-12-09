# Loading Themes in Wolfram

Notebook color themes (`.nbtheme`) are supported in Wolfram Language **15+**.
A single `.nbtheme` file holds both the light and dark variants.

## Install

The FrontEnd only indexes `.nbtheme` files that live **alongside the built-in
themes in the application bundle** — it does *not* scan the user-level
`$UserBaseDirectory/SystemFiles/FrontEnd/Assets`. Copy the file into the bundle:

```sh
sudo cp wolfram/future-earth/"Future Earth.nbtheme" \
  /Applications/Wolfram.app/Contents/SystemFiles/FrontEnd/Assets/
```

> `sudo` is required: macOS App Management protects signed apps in
> `/Applications`. Grant your terminal **App Management** access if prompted.

Caveats for the bundle location:

- Writing into the bundle **invalidates Wolfram's code signature**. In practice
  the FrontEnd still launches fine, but be aware of it.
- The file is **removed on every Wolfram update** — re-copy after upgrading.

## Activate

1. **Fully quit and relaunch** the Wolfram app (Cmd+Q — the theme list is built
   at launch, so closing the window or `RebuildFrontEndCache` is not enough).
2. Open **Preferences** > **Appearance** > **Theme**.
3. Select **Future Earth**.

To confirm the FrontEnd sees it, evaluate:

```wolfram
FrontEnd`Private`SortedNotebookThemeExpressions[] /. t_Association :> t["Name"]
```

The theme follows the notebook's light/dark mode automatically (controlled by the
`LightDark` option), using `LightModeColors` or `DarkModeColors` as appropriate.

**Saved output keeps the colors it was made with.** Some outputs, such as
`Dataset`'s key column, choose their colors for the current light/dark mode
when they are generated. Saved output (documentation examples, older
notebooks) keeps those colors, so a Dataset made in light mode still shows a
light-gray key column in dark mode. Re-evaluate the cell (Shift+Enter) to
regenerate it. This isn't a theme problem, and no `.nbtheme` or `init.m`
change is needed.

## Theme Structure

Each variant defines the slots consumed by `ThemeColor[...]`:

- `Foreground`, `Background`
- `Accent0`–`Accent9` — titles/sections, cell labels & brackets, entities,
  quantities, chat cells, external-evaluate cells, errors, hyperlinks
- `Syntax1`–`Syntax8` — undefined symbols, scoped locals, strings, comments,
  function-head and bracket highlights, defined symbols
- `SyntaxError1`–`SyntaxError6` — extra arguments, syntax errors, scope
  conflicts, mismatched head/bracket highlights

Colors are given as `LABColor[L, a, b]`, matching the format of the built-in
`Wolfram Default.nbtheme`.
