Starting from version 2 of Smart Completion, the mod is now customizable not only with resource packs but also from the game itself using the `/smartcompletion` command.

There are four main config categories:
- [[Basic Settings|Settings]]
- [[Suggestion Style Settings]]
- [[Flatcase Splitting Settings]]
- [[Cache Settings]]

> [!IMPORTANT]
> If you're using a Minecraft version lower than 1.20.3, or an older version of Smart Completion,
> some of these settings won't be available, and you may need to edit them by creating a resource pack.
> Additionally, the names of these settings files changed on version 2. For more information regarding older versions, see [[Smart Completion Settings (v1)]]

> [!NOTE]
> All the settings of this mod can be defined by resource packs and overridden by users.
> 
> The user config is stored under the `<Minecraft-directory>/config/smart-completion` folder, and uses the same JSON format as resource packs do.
> The `/smartcompletion` command modifies these files at runtime as needed.
> 
> Resource packs store these files under the `smart-completion` path.
> As an example, you may want to see the [source for the built-in pack](https://github.com/endorh/smart-completion/tree/v2/common/src/main/resources/assets/smartcompletion/), which contains documentation comments for each setting as well as the default values.