> [!IMPORTANT]
> If you're using a Minecraft version lower than 1.20.3, or an older version of Smart Completion,
> some of these settings won't be available, and you may need to edit them by creating a resource pack.
> Additionally, the names of these settings files changed on version 2. For more information regarding older versions, see [[Smart Completion Settings (v1)]]

These settings define how flatcase commands are split into words for matching.
- [File structure](#file-structure)
- [Set entries](#set-entries)
- [Example](#example)

> [!TIP]
> Resource packs may define these options under a `smart-completion/flatcase_splitting.json` file.
> 
> User config for these settings is managed by the `/smartcompletion flatcase_splitting` command under the `config/smart-completion/flatcase_splitting.json` file.

## File structure
The structure of this file consists of 2 set entries:
- `words` a set of lowercase words to find in commands (longer words are always preferred)
- `suffixes` a set of lowercase suffixes to merge into found words if gaps are left between them (it's just a dumb feature, you may ignore this)

Additionally, a `replace` boolean key may be defined, if you wish to replace the lists defined by resource packs with lower priority, rather
than add to them.

---
### Set Entries
Set entries can be defined with a variety of syntaxes, that enable you to define how to override the value from resource packs with lower priority:
- A JSON array:
  Adds to the value of lower priority packs (unless the global `replace` flag is `true`).
  ```json
  {
    "words": ["minceraft"]
  }
  ```
- An object with `include`/`exclude` arrays:
  Adds to and removes from the values in lower priority packs (unless the global `replace` flag is `true`).
  ```json
  {
    "words": {
      "include": [
        "minceraft"
      ],
      "exclude": [
        "minecraft"
      ]
    }
  }
  ```
- An object with a `replace` array:
  Replaces values from lower priority packs.
  ```json
  {
    "words": {
      "replace": [
        "minceraft"
      ]
    }
  }
  ```

## Example
```json
{
  "replace": false,

  "suffixes": [
    "s"
  ],

  "words": [
    "mine",
    "craft",
    "ability",
    "advancement",
    "always",
    "..."
  ]
}
```
You can also see the actual list of known words defined by the default [`flatcase_splitting.json`](https://github.com/endorh/smart-completion/blob/v2/common/src/main/resources/assets/smartcompletion/smart-completion/flatcase_splitting.json) file.