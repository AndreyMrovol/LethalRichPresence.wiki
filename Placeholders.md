LethalRichPresence uses placeholders to display information about the game you're playing. These placeholders are replaced with the actual information when the Rich Presence is displayed.
Placeholders are surrounded by percent signs `%` (e.g. `%currentplanet%`).
Placeholders can use `&` symbol at the beginning (e.g. `%&currentplanet%`) to make text lowercase and to remove spaces from it. This is useful for placeholders that are used in the Rich Presence's image keys, as Discord doesn't allow spaces in it.

Currently defined placeholders are:

| Placeholder       | Description                                       | Example              |
| ----------------- | ------------------------------------------------- | -------------------- |
| `currentplanet`   | The name of the map you're playing on.            | `41-Experimentation` |
| `currentweather`  | Current weather on the map you're playing on.     | `Eclipsed`           |
| `quota`           | The current quota.                                | `130`                |
| `quotafullfilled` | Current fullfillment of quota.                    | `0`                  |
| `quotacountifier` | Quota countifier. (e.g. 1st, 2nd, 3rd, 4th, etc.) | `1st`                |
| `collected`       | Collected scrap amount currently on ship.`        | `423`                |
| `timeleft`        | Time left to complete the quota.                  | `2 days`             |
| `onlineorlan`     | Network mode: Online or LAN.                      | `online` / `on LAN`  |
| `hosting`         | Hosting status.                                   | `hosting` / `member` |
| `partyprivacy`    | Party privacy.                                    | `public` / `private` |

Placeholders are defined in [PlaceholderResolver](https://github.com/AndreyMrovol/LethalRichPresence/blob/main/LethalRichPresence/Core/PlaceholderResolver.cs).
