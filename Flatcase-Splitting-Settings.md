> [!IMPORTANT]
> If you're using `v1.x` of Smart Completion some of these settings won't be available.
> Furthermore, the names of these settings/files were slightly different.
> 
> You may want to read [[Flatcase Splitting Settings (v1)]] instead.

> [!NOTE]
> If you're playing on a Minecraft version prior to `1.20.3`, you may need to edit these options by creating a resource pack,
> as the `/smartcompletion` command is not supported in earlier versions.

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

> [!NOTE]
> Unknown entries are tolerated and ignored for forwards compatibility.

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