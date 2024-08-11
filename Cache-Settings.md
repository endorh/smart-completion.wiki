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
## `enable_query_cache`
> Type: `boolean` Default: `true`

Enable cache features, according to the rest of the options. Useful to disable the cache altogether.

## `cache_blind_queries_on_type` 
> Type: `boolean` Default: `true`

Whether to cache blind queries while typing a single command.

## `cache_informed_queries_on_type`
> Type: `boolean` Default: `true`

Whether to cache informed queries while typing a single command

> [!TIP]
> The benefit of caching informed queries is significantly lower than that of caching blind queries.

## `cache_blind_queries`
> Type: `boolean` Default: `false`

Whether to cache blind queries across multiple commands.

> [!WARNING]
> This may cause nuisances if the commands you can execute change frequently.

## `cache_informed_queries`
> Type: `boolean` Default: `false`

Whether to cache informed queries across multiple commands.

> [!WARNING]
> This may cause nuisances if the commands you can execute change frequently.

> [!TIP]
> The benefit of caching informed queries is significantly lower than that of caching blind queries.

## `query_cache_max_entries`
> Type: `int` Default: `40`

Maximum number of entries to store in the cache. Separate for each query type.

> [!NOTE]
> Each entry can contain an arbitrary number of suggestions, so the memory usage is strictly bound by this setting.

## `query_cache_expiration_seconds`
> Type: `int` Default: `60`

Number of seconds after which a cache entry will expire.

> [!WARNING]
> Setting this too high will aggravate the nuisances caused by commands that change frequently.

## `enable_split_cache`
> Type: `boolean` Default: `true`

Enable caching the result of splitting flatcase commands.
Hides latency when opening the command prompt after the first time.

## `split_cache_max_entries`
> Type: `int` Default: `2048`

Maximum number of split commands to keep in the split cache.

# Example
The following is an example of the JSON format of the `smart-completion/cache.json` file, as can be found in the included
[default file](https://github.com/endorh/smart-completion/tree/v2/common/src/main/resources/assets/smartcompletion/smart-completion/cache.json).

<details>
<summary><code>cache.json</code></summary>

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
</details>