> [!IMPORTANT]
> If you're using a Minecraft version lower than 1.20.3, or an older version of Smart Completion,
> some of these settings won't be available, and you may need to edit them by creating a resource pack.
> Additionally, the names of these settings files changed on version 2. For more information regarding older versions, see [[Smart Completion Settings (v1)]]

These settings define how flatcase commands are split into words for matching.

> [!TIP]
> Resource packs may define these options under a `smart-completion/flatcase_splitting.json` file.
> 
> User config for these settings is managed by the `/smartcompletion flatcase_splitting` command under the `config/smart-completion/flatcase_splitting.json` file.

# Options
## `words`
> Type: `Set<lowercase-word>` Default: [`<see source>`](https://github.com/endorh/smart-completion/tree/v2/common/src/main/resources/assets/smartcompletion/smart-completion/flatcase_splitting.json)

Known words used to split flatcase commands

## `suffixes`
> Type: `Set<lowercase-word>` Default: `["s"]`

Suffixes that are recognized after a known word if found remaining between known words.

# Example
The following is an abbreviated example of the JSON format of the `smart-completion/flatcase_splitting.json` file.
To see the default list of known words, you may see the source for the included
[`flatcase_splitting.json`](https://github.com/endorh/smart-completion/tree/v2/common/src/main/resources/assets/smartcompletion/smart-completion/flatcase-splitting.json).

<details>
<summary><code>flatcase_splitting.json</code></summary>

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
</details>