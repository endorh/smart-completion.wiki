> [!IMPORTANT]
> You're reading documentation for the v1 of the Smart Completion mod.
> To read about the flatcase splitting settings for the latest version of this mod, go [[here|Flatcase Splitting Settings]].

This mod uses a list of known words to split commands spelled in `flatcase`, found at the [`command_splitting.json`](https://github.com/endorh/smart-completion/blob/1.20+/common/src/main/resources/assets/smartcompletion/smart-completion/command_splitting.json) file.
This file must be located within a `smart-completion` folder inside your resource pack.
- [File structure](#file-structure)
- [Example](#example)

## File structure
The structure of this file consists of 2 arrays:
- `words` a list of words to find in commands (longer words are always preferred)
- `suffixes` a list of suffixes to merge into found words if gaps are left between them (it's just a dumb feature, you may ignore this)

Additionally, a `replace` boolean key may be defined, if you wish to replace the lists defined by resource packs with lower priority, rather
than add to them.

## Example
```json
{
  "replace": false,
  "words": [
    "mine",
    "craft"
  ]
}
```
You can also see how the default [`command_splitting.json`](https://github.com/endorh/smart-completion/blob/1.20+/common/src/main/resources/assets/smartcompletion/smart-completion/command_splitting.json) file looks like.