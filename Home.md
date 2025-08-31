# Welcome to the Survival Mod Wiki!
**Please note: This wiki is a work in progress. I do my best to keep it updated regularly, but some information may not be completely up-to-date.**

## **The `/survival` Command**
The `/survival` command is a simple yet elegant tool for managing and displaying custom text to players.

Use Cases:
* **Rules**: You can define a set of server rules that any player can view at any time.
* **Material** List: Managing materials for a team project can be difficult. This feature allows you to create a shared list of required items and assign who is responsible for gathering them.
* **Changelog**: If you've updated your server or modpack, you can use this command to provide players with a changelog they can easily access.

The `/survival` command has several subcommands. One is shared with the `/toggle` command:
* `language`: Changes the display language for the mod's text output for the player executing the command.

It also has three unique subcommands:
* `version`: Compares your installed version with the latest version available on Modrinth. It will notify you if an update is available.
* `autoupdate`: This is an administrative command, sometimes referred to as a 'hard reset'. It forces a rewrite of certain configuration files, which can be useful to fix critical issues or corruption.
* `reload`: Reloads the `survival.json` file located in `config/survival/version/survival.json`. This applies any manual changes you've made to the text outputs without requiring a server or game restart.
  * **Quick side note**: The `reload` command only updates the content of existing text outputs. It cannot be used to add entirely new subcommands; a full restart is required for that.



## **The `/toggle` Command**
The /toggle command allows you to track various player statistics and display them in different ways on your screen.

/toggle timeplayed
This command displays your total playtime on the current world in your action bar.
Note: This feature reads the playtime statistic directly from your playerdata file within the world save.

/toggle [statistic_target] [display_location] [statistic_type]
This command may look complex because of its parameters, but the structure is straightforward:
1. `[statistic_target]`: This can be any block (e.g., `stone`), item, or entity (e.g., `zombie`) that has a trackable statistic.
2. `[display_location]`: Where the information should be displayed. The available options are:
  * `chat`: Shows updates as messages in the chat window.
  * `actionbar`: Shows a constantly updated message right above your hotbar.
  * `title`: Shows a constantly updated message in the center of your screen.
3. `[statistic_type]`: The specific action you want to track. Common types include `mined` for blocks, or `killed` and `killed_by` for entities.

Examples:
If you execute the command:
`/toggle stone actionbar mined`
The following text would appear in your action bar:
***
      You've mined X stone
***
If you execute this command:
`/toggle zombie chat killed`
The following messages would appear in your chat at certain intervals:
***
      You've killed 10 zombies.
      You've killed 20 zombies.
      ...
***
The `actionbar` and `title` displays update constantly in real-time. The `chat` display, by default, only sends a message in increments. This frequency can be changed in the `conf.json` file by modifying the `"ChatMsgFrequency"` value.





## **Bugs & Notes**
The Survival Mod is in an early stage of development. As a result, there are some known bugs and issues. Here is a list of them:

The Nether_shelter_1 and Nether_shelter_2 structures are identical and currently spawn in a predictable grid-like pattern on the Nether roof.

Structures in Plains biomes tend to generate in clusters when space allows.

All custom End structures have a chance to generate partially or fully in the void.

The loot tables in most custom structures are not yet balanced and are often considered overpowered.

Currently, there are no custom structures that generate in tundra or other snowy biomes.