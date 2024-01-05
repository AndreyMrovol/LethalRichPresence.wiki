Config file allows you to define details displayed by Rich Presence:
You can use **[placeholders](Placeholders.md)** to display information about current game.

| Key         | Description                                                                                                          | Default               |
| ----------- | -------------------------------------------------------------------------------------------------------------------- | --------------------- |
| `AppID`     | Discord application ID. You can get it from [Discord Developer Portal](https://discord.com/developers/applications). | `1184272051075305483` |
| `Debugging` | Enables debug logging.                                                                                               | `true`                |

### Party settings

| Key                     | Description                                          | Default |
| ----------------------- | ---------------------------------------------------- | ------- |
| `AllowJoin`             | Allow players to join your game from Discord.        | `true`  |
| `JoinOnlyInPublicLobby` | Allow players to join your game only if it's public. | `false` |

## Presence

| Key                    | Description                                   | Default                                                  | Resolved to (example)          |
| ---------------------- | --------------------------------------------- | -------------------------------------------------------- | ------------------------------ |
| `ActivityPlayers`      | Display number of players in RichPresence.    | `true`                                                   | -                              |
| `DisplayLivingPlayers` | Display amount of currently alive players.    | `false `                                                 | -                              |
| `ActivityDetails`      | Activity details (first line of RichPresence) | `%quotacountifier% quota: %quota% (%collected% on ship)` | `1st quota: 130 (423 on ship)` |
| `ActivityState`        | Activity state (second line of RichPresence)  | `%timeleft% left, playing %onlineorlan%`                 | `2 days left, playing online`  |

### In orbit

![In orbit](https://i.imgur.com/mNVl4w5.png)

| Key                   | Description                 | Default            | Resolved to (example) |
| --------------------- | --------------------------- | ------------------ | --------------------- |
| `OrbitLargeImage`     | Large image key for orbit.  | `inorbit`          | `inorbit`             |
| `OrbitLargeImageText` | Large image text for orbit. | `In orbit`         | `In orbit`            |
| `OrbitSmallImage`     | Small image key for orbit.  | `%&currentplanet%` | `41-experimentation`  |
| `OrbitSmallImageText` | Small image text for orbit. | `%currentplanet%`  | `41-Experimentation`  |

### In game

![In game](https://i.imgur.com/cDnEmDE.png)

| Key                    | Description                | Default             | Resolved to (example) |
| ---------------------- | -------------------------- | ------------------- | --------------------- |
| `PlanetLargeImage`     | Large image key for game.  | `%&currentplanet%`  | `7-dine`              |
| `PlanetLargeImageText` | Large image text for game. | `%currentplanet%`   | `7-Dine`              |
| `PlanetSmallImage`     | Small image key for game.  | `%&currentweather%` | `eclipsed`            |
| `PlanetSmallImageText` | Small image text for game. | `%currentweather%`  | `Eclipsed`            |

### Main menu

![Main menu](https://i.imgur.com/sAO9IJx.png)

| Key                  | Description                    | Default    | Resolved to (example) |
| -------------------- | ------------------------------ | ---------- | --------------------- |
| `MainMenuLargeImage` | Large image key for main menu. | `mainmenu` | `mainmenu`            |

### Fired sequence

![Fired sequence](https://i.imgur.com/QhF38jD.png)

| Key                       | Description                         | Default | Resolved to (example) |
| ------------------------- | ----------------------------------- | ------- | --------------------- |
| `FiredSequenceLargeImage` | Large image key for fired sequence. | `fired` | `fired`               |
