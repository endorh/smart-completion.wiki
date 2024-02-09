This mod is client only, but supports custom commands, defined by other mods, datapacks or server plugins.

- [Implementation](#implementation)
- [Suggestion Filtering](#suggestion-filtering)
  - [Smart Matching](#smart-matching)
  - [Dumb/Fallback Matching](#dumbfallback-matching)
  - [Word Splitting](#word-splitting)
- [Suggestion Sorting](#suggestion-sorting)

## Implementation
Each time you want to get suggestions for a command argument, this mod sends two requests for completions to the server, one with the partially typed argument (informed) and one without (blind).
It then works under the assumption that the server will reply with all possible suggestions to the blind request.

![Diagram of the steps involved in matching the suggestions](https://github.com/endorh/smart-completion/raw/docs/images/matching-steps.png)

Once both lists of suggestions have been received, the mod uses its own algorithm to filter and sort the suggestions from both, by matching your partially typed argument against the initials of the words in each suggestion.

> [!NOTE]
> When a single argument contains more than one word, a third request (word) will be sent, omitting only the last word. This is just a minor technical distinction between what a word is, and what Minecraft considers a single argument from the client side.

> [!NOTE]
> If the server replies with suggestions for the informed request that were not matched by the matching algorithm, they will also be suggested after any other matched suggestion, highlighted with a different color (dark aqua by default).

> [!NOTE]
> Suggestions for most normal commands are known since the moment your client logs in a server and do not actually require a network request, this is only the case for some custom commands. This mod doesn't change any of that logic, it simply asks Minecraft to get the suggestions how it normally would, but twice. However, that's a little more complex to explain than simply saying it sends two requests for suggestions, which also expresses the fact that the mod will work with any kind of custom server commands.

## Suggestion Filtering
Suggestions are matched to your partially typed arguments using two different approaches:
- A (smart) match between *parts* of your query and the initials of the *parts*
  of the suggestion (`[g]ame[r]ule`)
- A (dumb/fallback) search of each *part* of your query in the suggestion, in order
  (`ga(me)r(ul)e`)

A suggestion will be shown if any of these approaches matches it, but smart matches will be shown first.

### Smart Matching
The smart matching algorithm splits both your query and a suggestion in *parts* or *words* (see below on [word splitting](#word-splitting)).
Then, the algorithm will try to split each part of your query in a way that can match the initials of the parts of the suggestion in order, disregarding case.

> [!TIP]
> In general, you won't need to type different multiple words in your query, but it may be useful to enforce a specific split.

### Dumb/Fallback Matching
The dumb matching algorithm will only split your query in *parts*, not the suggestion. Then, it will try to find each part of your query in the suggestion in order, disregarding case.

This lets you find text within suggestions that may not be at the start of a *part*/*word* of a suggestion.

> [!NOTE]
> The exact implementation for the matching method can be found in the source of the [MultiMatcher](https://github.com/endorh/smart-completion/blob/main/common/src/main/java/endorh/smartcompletion/MultiMatcher.java) class, and it's described by the tests of [SmartCommandCompletionTest](https://github.com/endorh/smart-completion/blob/main/common/src/test/java/endorh/smartcompletion/SmartCommandCompletionTest.java).

### Word Splitting
Both matching algorithm described above are based in word splitting. This mod recognizes the following *types of parts/words*:
- `space characters`
- `camelCase`
- `snake_case`
- `kebab-case`
- `dot.delimiter`
- `colon:delimiter`
- changes between letter characters and other non-letter characters, such as numbers

These word delimiters may be mixed in any way.

In addition, if a suggestion cannot be split by any of the above methods, the mod will assume it's written in `flatcase` (like most Minecraft commands, e.g., `gamerule`). In this case, the mod will use a list of known words to attempt to split the flat case into fragments.

> [!NOTE]
> This list can be [[changed with a resource pack|Changing the List of Known Words used to Split Commands]], but by default contains all words used by Minecraft, Forge, Fabric and WorldEdit commands, as well as a few more.
> 
> You may contribute words to this list with a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/about-collaborative-development-models) to the default [`command_splitting.json`](https://github.com/endorh/smart-completion/blob/main/common/src/main/resources/assets/smartcompletion/smart-completion/command_splitting.json) file.

> [!NOTE]
> The algorithm to split `flatcase` can also swallow some suffix characters after words, if not part of another word. By default, it will swallow the `s` character after a word, assuming it's a plural form. This is a pointless feature, and I may remove it at any time.

> [!NOTE]
> The exact implementation of the word splitting algorithm can be found in the source for the [SmartCommandCompletion#split](https://github.com/endorh/smart-completion/blob/main/common/src/main/java/endorh/smartcompletion/SmartCommandCompletion.java#L57) and [SmartCommandCompletion#splitWord](https://github.com/endorh/smart-completion/blob/main/common/src/main/java/endorh/smartcompletion/SmartCommandCompletion.java#L96) methods.

## Suggestion Sorting
Suggestions are sorted by the following criteria, in descending order of priority:
- Smart matches > dumb matches > unexpected server suggestions (`[d]o(D)aylight[C]ycle > sen(dC)ommandFeedback`)
- more part matches > less part matches (`[d]o[I]nsomnia > [di]sableRaids`)
- matches where a single query part could've matched more than one suggestion part
  are sorted first (`[d]o(D)aylight[C]ycle > [d]oWeather[C]ycle`)
- less suggestion parts > more suggestion parts (`[d]o[I]nsomnia > [d]o[I]mmediateRespawn`)
- earlier matched parts > later matched parts (`[g]ame[m]ode > default[g]ame[m]ode`)
- shorter suggestions > longer suggestions (`[t]p > [t]ell`)
- original order from the server

> [!NOTE]
> The exact implementation of this sorting order can be found in the source for the [MultiMatch#compareTo](https://github.com/endorh/smart-completion/blob/1.20+/common/src/main/java/endorh/smartcompletion/MultiMatch.java#L89-L110) and [SmartCommandCompletion#sort](https://github.com/endorh/smart-completion/blob/1.20+/common/src/main/java/endorh/smartcompletion/SmartCommandCompletion.java#L94-L144) methods.