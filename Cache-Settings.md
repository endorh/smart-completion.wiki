> [!IMPORTANT]
> If you're using a Minecraft version lower than 1.20.3, or an older version of Smart Completion,
> some of these settings won't be available, and you may need to edit them by creating a resource pack.
> Additionally, the names of these settings files changed on version 2. For more information regarding older versions, see [[Smart Completion Settings (v1)]]

These settings are related to the different cache features of Smart Completion.
- [File structure](#file-structure)
- [Example](#example)

> [!TIP]
> Resource packs may define these options under a `smart-completion/cache.json` file.
> 
> User config for these settings is managed by the `/smartcompletion cache` command under the `config/smart-completion/cache.json` file.

## File structure
This file supports 7 [boolean entries](https://minecraft.wiki/w/Argument_types#brigadier:bool) and 3 [integer entries](https://minecraft.wiki/w/Argument_types#brigadier:integer).

Boolean entries:
- `enable_query_cache` Enable query cache, according to the rest of the options (default: `true`)
- `cache_blind_queries_on_type` Whether to cache blind queries while typing a single command (default: `true`)
- `cache_informed_queries_on_type` Whether to cache informed queries while typing a single command (default: `true`)
- `cache_blind_queries` Whether to cache blind queries across multiple commands (default: `false`)
- `cache_informed_queries` Whether to cache informed queries across multiple commands (default: `false`)
- `enable_split_cache` Enable caching the result of splitting flatcase commands (Hides latency when opening the command prompt after the first time) (default: `true`)

Integer entries:
- `query_cache_max_entries` Maximum number of entries to store in the cache (Separate for each query type) (default: `40`)
- `query_cache_expiration_seconds` Number of seconds after which a cache entry will expire (default: `60`)
- `split_cache_max_entries` Maximum number of split commands to keep in the split cache (default: 2048)

> [!TIP]
> The benefit of caching informed queries is significantly lower than that of caching blind queries.

> [!WARNING]
> Caching queries across commands may cause nuisances if the commands you can execute change frequently (e.g.: if you're just made an operator).
> 
> This will only be aggravated by high expiration times.

> [!NOTE]
> Each entry in the query cache can contain an arbitrary number of suggestions, so the memory usage isn't strictly bound by the number of entries.

Additionally, a `replace` boolean key may be defined if you wish to replace all styles defined by resource packs with lower priority, rather
than merge the styles.

Unknown entries are tolerated and ignored for backwards compatibility.

---
## Example
The default [`cache.json`](https://github.com/endorh/smart-completion/blob/v2/common/src/main/resources/assets/smartcompletion/smart-completion/cache.json) file looks as follows:
```json
{
  "replace": false,

  "enable_query_cache": true,
    "cache_blind_queries_on_type": true,
    "cache_informed_queries_on_type": true,

    "cache_blind_queries": false,
    "cache_informed_queries": false,

    "query_cache_max_entries": 40,
    "query_cache_expiration_seconds": 60,


  "enable_split_cache": true,
    "split_cache_max_entries": 2048
}
```