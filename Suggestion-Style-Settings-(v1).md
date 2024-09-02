> [!IMPORTANT]
> You're reading documentation for the v1 of the Smart Completion mod.
> To read about the suggestion style settings for the latest version of this mod, go [[here|Suggestion Style Settings]].

The style of suggestions is configured by the [`completion_style.json`](https://github.com/endorh/smart-completion/blob/1.20+/common/src/main/resources/assets/smartcompletion/smart-completion/completion_style.json) file.
This file must be located within a `smart-completion` folder inside your resource pack.
- [File structure](#file-structure)
- [Style entries](#style-entries)
- [Color entries](#color-entries)
- [Example](#example)

## File structure
This file supports 7 [style entries](#style-entries) and 2 [color entries](#color-entries).

Style entries:
- `suggestion` the default style for suggestions (default:&nbsp;`gray`)
- `match` the style for matches of words initials within suggestions (default:&nbsp;`blue`)
- `dumb_match` the style for fallback matches of your query within suggestions (default:&nbsp;`dark_aqua`)
- `prefix` the style for resource location namespaces (such as `minecraft:`) (default:&nbsp;`dark_gray`)

> [!NOTE]
> Resource location namespaces are only recognized if at the start of a suggestion.

- `repeat` the style for a potential alternate match of a word initial (default:&nbsp;`dark_aqua`)
- `unexpected` the style for unexpected suggestions from the server (affects the entire suggestion) (default:&nbsp;`dark_aqua`)
- `selected` the style applied to the selected suggestion (default:&nbsp;`#FFFF00`&nbsp;(yellow)) (since&nbsp;`v1.1.0`)

Color entries:
- `background` the color for the background behind suggestions (default:&nbsp;`#BD000000`) (since&nbsp;`v1.1.0`)
- `background_selected` the color for the background of the selected suggestion (default:&nbsp;`#BD242424`) (since&nbsp;`v1.1.0`)

---

Additionally, a `replace` boolean key may be defined, if you wish to replace all styles defined by resource packs with lower priority, rather
than merge the styles.

> [!NOTE]
> Unknown entries are tolerated and ignored for forwards compatibility.

---
### Style Entries
Style entries use the same syntax as Minecraft's [raw JSON text format](https://minecraft.wiki/w/Raw_JSON_text_format#Java_Edition), that is, it may contain the following properties:
- `color`, one of the following:
  - A named color (`black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`)
  - A custom color in RGB hexadecimal format (`#RRGGBB`) (does not support alpha channel (`#AARRGGBB`) nor the shorthand `#RGB` format)
- `bold` (`true`/`false`)
- `italic` (`true`/`false`)
- `underlined` (`true`/`false`)
- `strikethrough` (`true`/`false`)
- `obfuscated` (`true`/`false`)

### Color entries
Color entries use the same syntax as the `color` property of a style entry (as specified by Minecraft's [raw JSON text format](https://minecraft.wiki/w/Raw_JSON_text_format#Java_Edition)), optionally supporting an alpha channel.
That is, a color entry must be:
- A named color (`black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, 
`light_purple`, `yellow`, `white`)
- A custom color in ARGB/RGB hexadecimal (`#AARRGGBB`/`#RRGGBB`) (does not support shorthand `#RGB` nor `#ARGB` formats)

---
## Example
The default [`completion_style.json`](https://github.com/endorh/smart-completion/blob/1.20+/common/src/main/resources/assets/smartcompletion/smart-completion/completion_style.json) file looks as follows:
```json
{
  "replace": false,
  "suggestion": {
  },
  "match": {
    "color": "blue",
    "bold": true
  },
  "dumb_match": {
    "color": "dark_aqua"
  },
  "prefix": {
    "color": "dark_gray"
  },
  "repeat": {
    "color": "dark_aqua"
  },
  "unexpected": {
    "color": "dark_aqua"
  },
  "selected": {
    "color": "#FFFF00"
  },

  "background": "#BD000000",
  "background_selected": "#BD242424"
}
```