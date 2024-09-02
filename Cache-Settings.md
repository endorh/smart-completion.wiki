> [!IMPORTANT]
> If you're using `v1.x` of Smart Completion some of these settings won't be available.
> Furthermore, the names of these settings/files were slightly different.
> 
> You may want to read [[Smart Completion Settings (v1)]] instead.

> [!NOTE]
> If you're playing on a Minecraft version prior to `1.20.3`, you may need to edit these options by creating a resource pack,
> as the `/smartcompletion` command is not supported in earlier versions.

These settings are related to the different cache features of Smart Completion.
- [File structure](#file-structure)
- [Example](#example)

> [!TIP]
> Resource packs may define these options under a `smart-completion/cache.json` file.
> 
> User config for these settings is managed by the `/smartcompletion cache` command under the `config/smart-completion/cache.json` file.

## File structure
This file supports 6 [boolean entries](https://minecraft.wiki/w/Argument_types#brigadier:bool) and 3 [integer entries](https://minecraft.wiki/w/Argument_types#brigadier:integer).

Boolean entries:
- `enable_query_cache` Enable query cache, according to the rest of the options (default:&nbsp;`true`)
- `cache_blind_queries_on_type` Whether to cache blind queries while typing a single command (default:&nbsp;`true`)
- `cache_informed_queries_on_type` Whether to cache informed queries while typing a single command (default:&nbsp;`true`)
- `cache_blind_queries` Whether to cache blind queries across multiple commands (default:&nbsp;`false`)
- `cache_informed_queries` Whether to cache informed queries across multiple commands (default:&nbsp;`false`)
- `enable_split_cache` Enable caching the result of splitting flatcase commands (Hides latency when opening the command prompt after the first time) (default:&nbsp;`true`)

Integer entries:
- `query_cache_max_entries` Maximum number of entries to store in the cache (separate&nbsp;for&nbsp;each&nbsp;query&nbsp;type) (default:&nbsp;`40`)
- `query_cache_expiration_seconds` Number of seconds after which a cache entry will expire (default:&nbsp;`60`)
- `split_cache_max_entries` Maximum number of split commands to keep in the split cache (default:&nbsp;2048)

> [!TIP]
> The benefit of caching informed queries is significantly lower than that of caching blind queries.

> [!WARNING]
> Caching queries across commands may cause nuisances if the commands you can execute change frequently (e.g.: if you're just made an operator).
> 
> This will only be aggravated by high expiration times.

> [!NOTE]
> Each entry in the query cache can contain an arbitrary number of suggestions, so the memory usage isn't strictly bound by the number of entries.

---

Additionally, a `replace` boolean key may be defined if you wish to replace all styles defined by resource packs with lower priority, rather
than merge the styles.

> [!NOTE]
> Unknown entries are tolerated and ignored for forwards compatibility.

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