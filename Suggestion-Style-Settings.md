> [!IMPORTANT]
> If you're using a Minecraft version lower than 1.20.3, or an older version of Smart Completion,
> some of these settings won't be available, and you may need to edit them by creating a resource pack.
> Additionally, the names of these settings files changed on version 2. For more information regarding older versions, see [[Smart Completion Settings (v1)]]

These settings define how suggestions are displayed, as long as the [[`enable_suggestion_highlighting`|Settings#enable_suggestion_highlighting]] option is set to `true`.

> [!TIP]
> Resource packs may define these options under a `smart-completion/style.json` file.
> 
> User config for these settings is managed by the `/smartcompletion style` command under the `config/smart-completion/style.json` file.

# Options
## `suggestion`
> Type: `Style` Default: `{}`

Base text style for all suggestions

## `match`
> Type: `Style` Default: `{color: "blue"}`

Style used for matched text in smart suggestions

## `weak_match`
> Type: `Style` Default: `{color: "dark_aqua"}`

Style used for matched text in weak suggestions

## `prefix`
> Type: `Style` Default: `{color: "dark_gray"}`

Style used for prefixes (namespaces) in suggestions

## `repeat`
> Type: `Style` Default: `{color: "dark_aqua"}`

Style used for alternative matches for a query part that could've matched more than one suggestion part.

## `unexpected`
> Type: `Style Default: `{color: "dark_aqua"}`

Style used for unexpected vanilla suggestions.

## `selected`
> Type: `Style` Default: `{color: "#FFFF00"}`

Base text style for the selected suggestion.

## `background_color`
> Type: `#AARRGGBB/#RRGGBB color` Default: `#BD000000`

Color for the background of the suggestion list.

## `background_selected_color`
> Type: `#AARRGGBB/#RRGGBB color` Default: `#BD242424`

Color for the background of the selected suggestion.

## `ellipsis_color`
> Type `#AARRGGBB/#RRGGBB color` Default: `#80FFFFFF`

Color for the ellipsis dots above/below the suggestions list when scrolling is possible.

# Example
The following is an example of the JSON format of the `smart-completion/settings.json` file, as can be found in the included
[default file](https://github.com/endorh/smart-completion/tree/v2/common/src/main/resources/assets/smartcompletion/smart-completion/style.json).

<details>
<summary><code>style.json</code></summary>

```json
{
  "replace": false,

  "suggestion": {
  },
  "match": {
    "color": "blue"
  },
  "weak_match": {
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

  "background_color": "#BD000000",
  "background_selected_color": "#BD242424",
  "ellipsis_color": "#80FFFFFF"
}
```
</details>