> [!IMPORTANT]
> If you're using a Minecraft version lower than 1.20.3, or an older version of Smart Completion,
> some of these settings won't be available, and you may need to edit them by creating a resource pack.
> Additionally, the names of these settings files changed on version 2. For more information regarding older versions, see [[Smart Completion Settings (v1)]]

These settings define which features of Smart Completion are enabled.
- [File structure](#file-structure)
- [Example](#example)

> [!TIP]
> Resource packs may define these options under a `smart-completion/settings.json` file.
> 
> User config for these settings is managed by the `/smartcompletion` command under the `config/smart-completion/settings.json` file.

## File structure
This file supports 9 [boolean entries](https://minecraft.wiki/w/Argument_types#brigadier:bool) and 1 [integer entry](https://minecraft.wiki/w/Argument_types#brigadier:integer).

Boolean entries:
- `enabled` Enable or disable the entire mod (default: `true`)
- `enable_completion_keys` Enable completion keys, such as `<Ctrl>+<Space>` and `<Enter>` (These keys may conflict with other mods that provide features to the chat screen) (default: `true`)
- `enable_completion_with_enter` Accept the current selection when pressing `<Enter>` on a command that's known to be incomplete (default: `true`)
- `enforce_show_suggestions_on_slash` Display suggestions as soon as you open the command prompt (This can be annoying, as it gets in the way of using the command history) (default: `false`)
- `enable_suggestion_highlighting` Highlight suggestions to display how your query matched them (This requires replacing the rendering logic of the suggestion list, and may conflict with other mods that do the same) (default: `true`)
- `invert_suggestion_order` Display suggestions bottom up, so that the best suggestion is displayed the closest to the command bar and where your eyes are looking (does not affect the GUI for Command Blocks) (default: `true`)
- `include_smart_matches` Include suggestions whose initials match the letters of your query (default: `true`)
- `include_weak_matches` Include suggestions that contain your query anywhere (default: `true`)
- `include_unexpected_suggestions` Include unexpected suggestions from the server that were not known at the point you started typing the last argument (default: `true`)

Integer entries
- `minimum_weak_match_length` Minimum length for queries to report back weak matches (default: `2`)

> [!TIP]
> There are some commands for which only the server knows if they're complete, such as most WorldEdit commands.
> What determines that a command is known to be incomplete is whether your text appears in red in the command bar or not.

> [!TIP]
> Unexpected suggestions include the `[` or `{` characters in `entity selectors` or `item stack` arguments that the server suggests after you've typed
> a correct base selector/id.

Additionally, a `replace` boolean key may be defined if you wish to replace all styles defined by resource packs with lower priority, rather
than merge the styles.

Unknown entries are tolerated and ignored for backwards compatibility.

---
## Example
The default [`settings.json`](https://github.com/endorh/smart-completion/blob/v2/common/src/main/resources/assets/smartcompletion/smart-completion/settings.json) file looks as follows:
```json
{
  "replace": false,
  "enabled": true,

    "enable_completion_keys": true,
      "enable_completion_with_enter": true,
      "enforce_show_suggestions_on_slash": false,
    "enable_suggestion_highlighting": true,
      "invert_suggestion_order": true,

    "include_smart_matches": true,
    "include_weak_matches": true,
      "minimum_weak_match_length": 2
    "include_unexpected_suggestions": true,
}
```