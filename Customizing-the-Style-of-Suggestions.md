The style of suggestions is configured by the [`completion_style.json`](https://github.com/endorh/smart-completion/blob/main/common/src/main/resources/assets/smartcompletion/smart-completion/completion_style.json) file.
This file must be located within a `smart-completion` folder inside your resource pack.
- [File structure](#file-structure)
- [Styles](#styles)
- [Example](#example)

## File structure
The structure of this file consists of 6 keys containing a style object each:
- `suggestion` the default style for suggestions (defaults to `gray` text if unspecified)
- `match` the style for matches of words initials within suggestions (default: `blue`)
- `dumb_match` the style for fallback matches of your query within suggestions (default: `dark_aqua`)
- `prefix` the style for resource location namespaces (such as `minecraft:`) (default: `dark_gray`)
  (resource location namespaces are only recognized if at the start of a suggestion)
- `repeat` the style for a potential alternate match of a word initial (default: `dark_aqua`)
- `unexpected` the style for unexpected suggestions from the server (affects the entire suggestion) (default: `dark_aqua`)

Additionally, a `replace` boolean key may be defined, if you wish to replace all styles defined by resource packs with lower priority, rather
than merge the styles.

## Styles
Each style object uses the same syntax of Minecraft's [raw JSON text format](https://minecraft.fandom.com/wiki/Raw_JSON_text_format#Java_Edition), that is, it may contain the following properties:
- `color` (a named color (`black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`) or `#<hex>` to use an arbitrary color in hexadecimal format (must use 6 digits))
- `bold` (`true`/`false`)
- `italic` (`true`/`false`)
- `underlined` (`true`/`false`)
- `strikethrough` (`true`/`false`)
- `obfuscated` (`true`/`false`)

## Example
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
  }
}
```