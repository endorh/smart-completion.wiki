> [!IMPORTANT]
> If you're using a Minecraft version lower than 1.20.3, or an older version of Smart Completion,
> some of these settings won't be available, and you may need to edit them by creating a resource pack.
> Additionally, the names of these settings files changed on version 2. For more information regarding older versions, see [[Smart Completion Settings (v1)]]

These settings define which features of Smart Completion are enabled.

> [!TIP]
> Resource packs may define these options under a `smart-completion/settings.json` file.
> 
> User config for these settings is managed by the `/smartcompletion` command under the `config/smart-completion/settings.json` file.

# Options
## `enabled`
> Type: `boolean` Default: `true`

Enables or disables the entire mod.

## `enable_completion_keys`
> Type: `boolean` Default: `true`

Enables completion keys, such as `<Ctrl>+<Space>` and `<Enter>`.
These keys may conflict with other mods that provide features to the chat screen.

## `enable_completion_with_enter`
> Type: `boolean` Default: `true` Depends on: `enable_completion_keys`

If enabled, will accept the current selection when pressing `<Enter>` on a command that's known to be incomplete.

> [!TIP]
> There are some commands where only the server knows if they're complete, such as most WorldEdit commands.
> What determines that a command is known to be incomplete is whether your text appears in red in the command bar or not.

## `enforce_show_suggestions_on_slash`
> Type: `boolean` Default: `false` Depends on: `enable_completion_keys`

If enabled, will display suggestions as soon as you open the command prompt.
This can be annoying, as it gets in the way of using the command history.

## `enable_suggestion_highlighting`
> Type: `boolean` Default: `true`

If enabled, will highlight suggestions to display how your query matched them.
This requires replacing the rendering logic of the suggestion list, and may conflict with other mods that do the same.

## `invert_suggestion_order`
> Type: `boolean` Default: `true` Depends on: `enable_suggestion_highlighting`

If enabled, will display suggestions bottom up, so that the best suggestion is displayed the closest to the command bar and where your eyes are looking.

> [!TIP]
> This option does not affect the GUI for Command Blocks, since there the suggestions appear below the command bar.

## `include_smart_matches`
> Type: `boolean` Default: `true`

Include suggestions whose initials match the letters of your query.

## `include_weak_matches`
> Type: `boolean` Default: `true`

Include suggestions that contain your query anywhere.

## `minimum_weak_match_length`
> Type: `int` Default: `2` Depends on: `include_weak_matches`

Minimum length for queries to report back weak matches.

## `include_unexpected_suggestions`
> Type: `boolean` Default: `true`

Include unexpected suggestions from the server that were not known at the point you started typing the last argument.

> [!TIP]
> These include the `[` or `{` characters in `entity selectors` or `item stack` arguments that the server suggests after you've typed
> a correct base selector/id.

# Example
The following is an example of the JSON format of the `smart-completion/settings.json` file, as can be found in the included
[default file](https://github.com/endorh/smart-completion/tree/v2/common/src/main/resources/assets/smartcompletion/smart-completion/settings.json).

<details>
<summary><code>settings.json</code></summary>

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
</details>