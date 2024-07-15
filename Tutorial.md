# Overview

Welcome to the plugin tutorial for **DropParty**, a simple plugin for hosting drop parties for your players! To recap, in this lite version, the plugin supports 2 ways to throw drop parties:
- Throw drop party in chat (players click on a message for items)
- Throw drop party into inventories (items drop into online player inventories)

Note: For most use-cases, you have no need to touch config files at all. The default `config.yml` is good enough for most cases while party-specific configurations can be managed via an in-game UI! The available configuration options are also clearly listed within the in-game editor.

# Initial Setup

The initial setup of the plugin is very simple. By default, the plugin works out of the box and you can start throwing an example party in-game (`/dp throw chat example`). Simply **[download the JAR file from spigot](https://www.spigotmc.org/resources/dropparty.118050/)**, drop it into your server and do a quick restart!

# General Configurations

General options are found at the very top of `config.yml` under the **General Configurations** section and the fields are as listed below:
```
lang-file: en.yml
chat-drop-enabled: true
inventory-drop-enabled: true
```
The plugin comes default with the English language. However, you can easily create a file in another language, drop it within the `lang` folder of the plugin and then update the `lang-file` field above in your `config.yml` to use the new file.

For the rest of the 2 options, they correspond to each of the possible drop party types. By default, all are enabled but if you are super particular about performance, disabling those that you do not use may help a bit. Note that performance impact is really **minimal, if not none** so don't expect disabling drop parties to change anything much.

# Sound & Particles Configurations 

The sound & particles section can be found within the **Sound & Particles Configurations** section. The fields provided are as listed below:
```
drop-sound: ENTITY_PLAYER_LEVELUP
sound-types:
  - ENTITY_FIREWORK_ROCKET_LAUNCH
effects:
  - VILLAGER_HAPPY
```
The `drop-sound` determines the sound played when a drop party is started. This can be a good way to alert your players who are alt-tabbed but have sound enabled when a party is being thrown.

The `sound-types` and `effects` determine the selection list of sound/effects that can be configured when items are being thrown. This selection list is used when configuring parties via the in-game UI.

# Miscellaneous Configurations

There are 2 miscellaneous configurations that are as below:
```
max-inv-pages: 10
parties-per-page: 10
```
The max-inv-pages determines the number of pages of inventories for putting the drop party items when using the in-game UI editor. By default, this is set to 10 but you can increase this limit if you are creating a massive drop party.

# DropPartyFiesta Options (Premium)

The following options are presented in the config file but are only available in the premium version ([**DropPartyFiesta**](https://www.spigotmc.org/resources/droppartyfiesta.113746/)). For their usage, you may refer to the [**premium wiki**](https://github.com/tjtanjin/DropPartyFiesta/wiki).
```
mob-drop-enabled: true
chat-drop-enabled: true
inventory-drop-enabled: true
show-boss-bar: true
boss-bar-colors: ["PURPLE", "PINK", "RED", "YELLOW", "GREEN", "BLUE"]
boss-bar-title: "&aDrop Party: %party_display_name%"
points-particle: SOUL_FIRE_FLAME
```

# Commands & Permissions

The plugin comes with the following permissions and their associated commands/actions:

**Permission Nodes Recommended for Players:**
- `None` (players should not be able to throw drop parties or they could give themselves unlimited items)

**Permission Nodes Recommended for Admins:**
- `dp.*` (gives access to all commands)

- `dp.create`
  - Command: /dp create <party>
  - Description: creates a drop party

- `dp.edit`
  - Command: /dp edit <party>
  - Description: edits a drop party

- `dp.delete`
  - Command: /dp delete <party>
  - Description: deletes a drop party

- `dp.clone`
  - Command: /dp clone <existing_party> <new_party>
  - Description: clones a drop party

- `dp.list`
  - Command: /dp list
  - Description: lists all parties

- `dp.setdisplayname`
  - Command: /dp setdisplayname <party> <display name>
  - Description: sets the display name of a party

- `dp.help`
  - Command: /dp help
  - Description: shows all commands

- `dp.reload`
  - Command: /dp reload
  - Description: reloads the plugin

- `dp.throw.*`
  - Command: /dp throw
  - Description: throws all types of drop parties

- `dp.throw.chat`
  - Command: /dp throw chat <party>
  - Description: throws chat drop parties

- `dp.throw.inventory`
  - Command: /dp throw inventory <party>
  - Description: throws inventory drop parties

- `dp.stop`
  - Command: /dp stop <name>
  - Description: stops drop party (if name is not provided, stops all drop parties)

# In-Game Editor

The in-game editor is well furnished for you to configure your drop parties. Here is an example of how the UI looks:
![2024-07-15_02 14 42](https://github.com/user-attachments/assets/cbd776eb-aaa7-4066-8382-d24580034950)

The entire section on the left shows the 14 available options on this lite version which you may interact with to configure your drop party. The top-right section is where you'll place the items you wish to include in the drop parties. Finally, the bottom-right section is where you may view a summary by hovering over the compass, navigate the inventory pages as well as save your configurations. When in doubt, hover over the items and you will get a clear explanation such as below:
![2024-07-15_02 21 15](https://github.com/user-attachments/assets/2bf71366-f9c5-45cc-8a53-3981d2bc731a)

# Hex Color Codes
The plugin also supports hex color codes in messages. An example usage for red (#ff0000) color in the reload message is as shown below:
- '#ff0000DropParty has been reloaded!'

Note that since `#` is now identified as a special character for hex color code, you will need to escape it with `\#` if you want to use `#` in your string without it being interpreted as a color code.

Normal minecraft color codes (e.g. `'&c'`) are still supported!

# GUI Customisation

While the GUI is fully customisable, this is not encouraged since the GUI is only viewed and used by admins. However, if you insist, you may refer to the default configurations for the GUI which has detailed comments on how you may change the UI.

# Migration Guide

This section is relevant if you're looking to migrate from [**DropParty**](https://www.spigotmc.org/resources/dropparty.118050/) over to [**DropPartyFiesta**](https://www.spigotmc.org/resources/droppartyfiesta.113746/). Migration can be done in 3 quick steps:

1) Replace the lite version JAR with the premium version JAR and restart your server.
2) Copy the contents of your parties folder from `dropparty` folder into `droppartyfiesta` folder and reload the plugin.
3) If you are using any permission nodes, update it to match the premium plugin (e.g. `dp.throw.*` -> `dpfiesta.throw.*`).

Note: It is **not recommended** to copy over the `lang/en.yml` file and `menu/party.yml` files as the premium version has new fields not present in the lite version. If you do choose to copy those over, you will have to manually patch the missing fields.
