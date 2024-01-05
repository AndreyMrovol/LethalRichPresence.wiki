# Welcome to the LethalRichPresence wiki!

LethalRichPresence is a mod for [Lethal Company](https://store.steampowered.com/app/1966720/Lethal_Company/) that adds Discord Rich Presence support. It allows you to display information about the game you're playing on Discord. It also allows you to join other players' games from Discord.

## Installation

The recommended way to install LethalRichPresence is to use [Thunderstore](https://thunderstore.io/c/lethal-company/p/mrov/LethalRichPresence/). You can also download the latest release from [GitHub](https://github.com/AndreyMrovol/LethalRichPresence/releases).

## Configuration

LethalRichPresence uses a configuration file to define details displayed by Rich Presence. You can find it in `BepInEx/config/LethalRichPresence.cfg`. **[See more about configuration](Config.md)**.

### Placeholders

LethalRichPresence uses placeholders to display information about the game you're playing. **[See more about placeholders](Placeholders.md)**.

## Screenshots

![In orbit](https://i.imgur.com/mNVl4w5.png)
![In game](https://i.imgur.com/cDnEmDE.png)
![Main menu](https://i.imgur.com/sAO9IJx.png)
![Fired sequence](https://i.imgur.com/QhF38jD.png)

## Features

I created this mod to address missing features in other Rich Presence mods, namely [LethalCompanyDRP by Giltong](https://thunderstore.io/c/lethal-company/p/Giltong/LethalCompanyDRP/) and [Discord Rich Presence by squidypal](https://thunderstore.io/c/lethal-company/p/squidypal/Discord_Rich_Presence/). Here's a comparison of features:

| Feature                         | LethalRichPresence | LethalCompanyDRP | Discord Rich Presence |
| ------------------------------- | ------------------ | ---------------- | --------------------- |
| Display current planet          | 🟢                 | 🟡 (small image) | 🔴                    |
| **Modded moons support**        | 🟢                 | 🔴               | 🔴                    |
| Display current weather         | 🟢                 | 🔴               | 🔴                    |
| Display current quota           | 🟢                 | 🟢               | 🟢                    |
| Display collected scrap         | 🟢                 | 🔴               | 🔴                    |
| Display time left               | 🟢                 | 🟢               | 🟢                    |
| Display number of players       | 🟢                 | 🟢               | 🔴                    |
| **Allow joining from Discord**  | 🟢                 | 🔴               | 🔴                    |
| **Configurable game details**   | 🟢                 | 🔴               | 🔴                    |
| **Configurable Discord App ID** | 🟢                 | 🟢               | 🔴                    |

## License

LethalRichPresence is licensed under the [MIT License](https://github.com/AndreyMrovol/LethalRichPresence/blob/main/LICENSE).

## Contributing

If you want to contribute to this project, feel free to fork this repo and create a pull request. You can also create an issue if you have any suggestions or found a bug.

## Credits

Thanks to CDAGaming for [Minecraft's CraftPresence mod](https://gitlab.com/CDAGaming/CraftPresence), which was a major inspiration for me to create this mod.

This project uses [LethalCompanyTemplate](https://github.com/LethalCompany/LethalCompanyTemplate), licensed under [MIT License](https://github.com/LethalCompany/LethalCompanyTemplate/blob/main/LICENSE).

Thanks to Giltong for the [original plugin](https://thunderstore.io/c/lethal-company/p/Giltong/LethalCompanyDRP/), I couldn't have learned the basics without it. [Mod's Github page](https://github.com/giltong/LethalCompanyDRP/)

Thanks to tinyhoot for the [ShipLoot mod](https://thunderstore.io/c/lethal-company/p/tinyhoot/ShipLoot/), which [modified](https://github.com/tinyhoot/ShipLoot/pull/2) calculations I use for counting the loot values (licensed under [MIT license](https://github.com/tinyhoot/ShipLoot/blob/main/LICENSE)).

Thanks to all the people suggesting changes, reporting bugs and testing the mod!
