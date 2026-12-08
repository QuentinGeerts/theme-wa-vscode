# Wa — VS Code theme 🌸

A calm color theme based on traditional Japanese colors: sumi-ink backgrounds, washi-paper text,
cherry-blossom accents. Two variants: **Wa Dark** and **Wa Light**.

![Wa Dark: Source Control view with the Commit button and badges, a diff, and test output in the integrated terminal](images/wa-dark.png)

![Wa Light: the same view in the light variant](images/wa-light.png)

It pairs with [theme-wa-terminal](https://github.com/QuentinGeerts/theme-wa-terminal), which brings the same
colors to Windows Terminal and PowerShell, along with the fonts used below.

## Installation

The packaged theme is in `dist/`, so no build tool is needed:

```powershell
git clone https://github.com/QuentinGeerts/theme-wa-vscode.git
code --install-extension .\theme-wa-vscode\dist\wa-1.0.0.vsix
```

Then pick it with **Ctrl+K Ctrl+T** (*Preferences: Color Theme*), or in `settings.json`:

```jsonc
"workbench.colorTheme": "Wa Dark",
"workbench.preferredDarkColorTheme": "Wa Dark",
"workbench.preferredLightColorTheme": "Wa Light"
```

The theme was designed with **IBM Plex Mono** (`"editor.fontFamily": "'IBM Plex Mono', 'JetBrains Mono', monospace"`).

## Palette

| Name | Dark | Light | Meaning | Used for |
|---|---|---|---|---|
| Sakura | `#F596AA` | `#B83E64` | cherry blossom | accent, functions, tags, cursor |
| Shu | `#EB6E4B` | `#BF4520` | torii vermilion | keywords, errors |
| Kin | `#E6B422` | `#876500` | gold | numbers, warnings, modified |
| Matcha | `#9CBB5C` | `#557516` | matcha tea | strings, added |
| Asagi | `#48A6B8` | `#1E7183` | pale blue-green | parameters, attributes, info |
| Fuji | `#A59ACA` | `#6656A3` | wisteria | types, operators |
| Yamabuki | `#F8B500` | `#A35A00` | kerria yellow | constants, enum members |
| Kinari / ink | `#E8DCC6` | `#2A2930` | washi paper / ink | main text |
| Nibi | `#828282` | `#8A8378` | faded ink | comments |
| Background | `#1C1B22` | `#FAF6EE` | sumi ink / paper | editor |

## Development

Requirements: [PowerShell 7](https://aka.ms/powershell) and Node.js (for `npx`).

| To change | Edit |
|---|---|
| The colors | the `$palettes` table in `build.ps1` (the only place colors are defined) |
| Which color goes on which element | `src/template.json` (`{sakura}`, `{fg}`… are palette keys) |
| Name, version, declared themes | `package.json` |

```powershell
pwsh -File .\build.ps1                       # regenerates themes\wa-dark.json and themes\wa-light.json
npx @vscode/vsce ls                          # lists the files that go into the package
npx @vscode/vsce package --out dist/         # runs build.ps1, then writes dist\wa-<version>.vsix
code --install-extension .\dist\wa-1.0.0.vsix --force
```

`build.ps1` checks that the generated JSON is valid, that every color is well formed and that
`package.json` declares both themes. `.vscodeignore` keeps the package down to `themes/`, this README,
the changelog and the license.

To release a new version: bump `version` in `package.json`, add an entry to `CHANGELOG.md`, package again.

### Publishing on the Marketplace

The theme is not published. The `publisher` field is `local`, so the extension ID is `local.wa`.
Publishing requires a [Marketplace publisher](https://code.visualstudio.com/api/working-with-extensions/publishing-extension),
then `npx @vscode/vsce publish`. Changing the publisher changes the extension ID: the `local.wa` copy
has to be uninstalled, but settings keep working because they refer to the theme by its label (*Wa Dark*).

## Layout

```
theme-wa-vscode/
├── package.json         extension manifest (themes declared under contributes.themes)
├── .vscodeignore        what stays out of the .vsix
├── build.ps1            palettes + generation of themes/*.json
├── src/template.json    theme template: VS Code UI colors and syntax highlighting
├── themes/              generated themes (Wa Dark, Wa Light)
├── dist/                packaged theme (.vsix)
├── images/              README screenshots (not packaged)
├── CHANGELOG.md
└── LICENSE
```

## License

[MIT](LICENSE). Colors are named after traditional Japanese colors (*nihon no dentō-shoku*).
