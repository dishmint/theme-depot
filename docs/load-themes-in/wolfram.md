# Loading Themes in Wolfram

Notebook color themes (`.nbtheme`) are supported in Wolfram Language **15+**.
A single `.nbtheme` file holds both the light and dark variants.

## Install

Copy the `.nbtheme` file into your user-level FrontEnd `Assets` directory:

```sh
mkdir -p ~/Library/Wolfram/SystemFiles/FrontEnd/Assets
cp wolfram/future-earth/"Future Earth.nbtheme" ~/Library/Wolfram/SystemFiles/FrontEnd/Assets/
```

> The exact path is `FileNameJoin[{$UserBaseDirectory, "SystemFiles", "FrontEnd", "Assets"}]`.
> Built-in themes live alongside the app in
> `/Applications/Wolfram.app/Contents/SystemFiles/FrontEnd/Assets/`.

## Activate

1. Restart the Wolfram FrontEnd (or evaluate `FrontEndExecute[FrontEndToken["RebuildFrontEndCache"]]`).
2. Open **Preferences** > **Appearance** > **Theme**.
3. Select **Future Earth**.

The theme follows the notebook's light/dark mode automatically (controlled by the
`LightDark` option), using `LightModeColors` or `DarkModeColors` as appropriate.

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
